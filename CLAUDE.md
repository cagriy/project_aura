# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Project Aura is ESP32-S3 air-quality station firmware. Built with PlatformIO on Arduino-ESP32 3.1.1 (ESP-IDF 5.3.x), targeting the Waveshare ESP32-S3-Touch-LCD-4.3 board. UI is LVGL v8.4. Filesystem is LittleFS on a 16MB custom partition layout (`partitions_16MB_littlefs.csv`).

## Build, flash, monitor

```
pio run -e project_aura
pio run -e project_aura -t upload
pio run -e project_aura -t uploadfs
pio device monitor -b 115200
```

Firmware version lives in `platformio.ini` as `-DAPP_VERSION=\"X.Y.Z\"`. Release flow is documented in `docs/releases/RELEASING.md` (Windows/PowerShell oriented).

Optional compile-time defaults go in `include/secrets.h` (copy from `include/secrets.h.example`, gitignored).

Pre-build scripts (`extra_scripts` in `platformio.ini`) generate:
- `scripts/set_build_id.py` — injects build id
- `scripts/generate_dashboard_gzip.py`, `generate_dac_gzip.py`, `generate_theme_gzip.py` — gzip the web assets that are compiled into flash

## Tests (native host)

Unity-based native tests run under the `native_test` PlatformIO env. No hardware required.

```
pio test -e native_test
pio test -e native_test -f test_sensor_manager    # run a single test folder
```

Windows helper: `scripts/run_tests.ps1`.

How the native env works (important when adding tests):
- `native_test` compiles a curated subset of `src/` listed explicitly in `build_src_filter` in `platformio.ini`. Adding a new source file under test means editing that filter.
- `test/prepend_mocks.py` prepends `test/mocks/` to the include path so mocks shadow real Arduino/ESP headers, and adds `test/mocks/*.{c,cpp,cc,cxx}` to the test sources.
- `-DUNIT_TEST` is defined for the native build; production code uses this to guard hardware-only code paths.

## Architecture

`src/main.cpp` is the Arduino entry point. `setup()` delegates almost entirely to `core/AppInit::{handleBootState, initManagersAndConfig, initBoardAndPeripherals, initLvglAndUi}`. `loop()` drives the sensor poll → UI → charts → web runtime → MQTT → storage pipeline, with a large branch for the OTA window that pauses LVGL and optionally diverts networking to the main loop.

Global singletons (storage, managers, UI controller, runtime state, command queue) are declared in `main.cpp` and composed into context structs (`AppInit::Context`, `UiContext`, `NetworkPlane::Context`) that are passed into every subsystem. There is no DI framework — just explicit context objects.

### Dual-core split

Networking runs on its own Core-0 task via `core/NetworkPlane`. When `NetworkPlane::start()` succeeds, `loop()` on Core-1 skips direct `networkManager.poll()` / `mqttManager.poll()` calls; otherwise it falls back to polling them from the main loop. A separate Core-0 task (`core/SafeRestart::safe_restart_via_core0`) handles controlled restarts so Core-0 initiates the restart (avoids the tiny IPC-task stack and a Cache-disabled panic seen when restart was initiated from Core-1). LVGL runs from the main loop via `lvgl_v8_port`.

### Managers and ownership

- `src/core/` — boot sequence, reliability, cross-cutting runtime state. `AppInit` / `BoardInit` orchestrate startup. `BootPolicy` + `BootState` implement Safe Boot (track boot count, roll back to last-known-good config after crash streak). `Watchdog`, `MemoryMonitor`, `SafeRestart`, `Logger`, `SystemEventPolicy`, `SystemLogFilter`, `MqttEventQueue`, `AirQualityEngine` also live here. The `*RuntimeState` classes (`ChartsRuntimeState`, `ConnectivityRuntime`, `MqttRuntimeState`, `WebRuntimeState`) are snapshots populated from `loop()` and consumed by the web / MQTT / UI layers — they decouple producers from consumers across the core boundary.
- `src/modules/` — feature managers: `SensorManager`, `StorageManager` (LittleFS config + last-known-good + VOC/pressure state), `NetworkManager` (`AuraNetworkManager`), `MqttManager` (+ `MqttPayloadBuilder`), `TimeManager`, `FanControl` (+ `DacAutoConfig`), `PressureHistory`, `ChartsHistory`.
- `src/drivers/` — thin I2C drivers, one per chip. Pressure (`Bmp3xx*`, `Bmp580`, `Dps310`) and RTC (`Pcf8523`, `Ds3231`) variants are auto-probed at boot via helpers like `Bmp3xxProbe`. Gas/PM sensors: `Sen66` (SEN66), `Sfa3x` (SFA30/SFA40), `Sen0466` (CO). DAC: `Gp8403`.
- `src/ui/` — LVGL screens (`screens.c`, `ui.c`, `ui_runtime.c`) plus C++ controllers (`UiController` and the `UiController*.cpp` feature files for Sensors, Graphs, Events, DAC, Network, Info). `UiController` is split across many `.cpp` files that share state through `UiControllerGraphsShared.h`. `ThemeManager`, `BacklightManager`, `NightModeManager`, `UiBootFlow`, `UiScreenFlow`, `UiRenderLoop`, `UiEventBinder`, `UiLocalization` are the orthogonal concerns. Fonts + images are generated `.c` files. Build excludes `src/ui/ui.c` — the LVGL Squareline-generated `ui.c` is intentionally not compiled; `screens.c`/`ui_runtime.c` are the active entry points.
- `src/web/` — HTTP layer. `WebTransport` is the abstraction; `WebTransportEspHttpServer.cpp` is the production implementation and `WebTransportArduino.cpp` is excluded from the production build (see `build_src_filter`). Handlers live in `WebHandlers*.cpp` (Portal/AP setup, Dashboard, Dac, Mqtt, Ota, Settings, System, Theme, Wifi, ShellAsset, ChartsApi). Page builders (`Web*Page.cpp`) render HTML; API handlers return JSON via `WebJsonUtils` / `WebApiUtils`. The `WebUiBridge` mediates between the UI controller and web handlers (deferred-reply dispatch mode is set after init). Most `Web*ApiUtils.cpp` / `Web*Utils.cpp` / `Web*SaveUtils.cpp` files are pure logic compiled into `native_test` and unit-tested.
- `src/config/` — `AppConfig.h` (build-time constants, pin map, timeouts) and `AppData` (runtime sensor struct).

### Storage layout (LittleFS)

`StorageManager` owns `/config.json`, `/last_good.json`, and the VOC/pressure history files. `BootPolicy` uses `last_good.json` to roll back after repeated boot failures. Chart and pressure histories persist periodically via `ChartsHistory`/`PressureHistory` `.save()`/`.load()` paths.

### Web assets

Dashboard / DAC / Theme pages are precompressed into `.gz` blobs embedded at compile time by the pre-build scripts above; served locally in both AP and STA modes. No CDN. The OTA flow pauses LVGL (`lvgl_port_request_pause`), blocks touch reads, and re-routes networking to the main loop while an upload is active — see the OTA branch of `loop()` in `src/main.cpp`.

### I2C bus

Shared bus on GPIO 8 (SDA) / GPIO 9 (SCL). `core/I2CHelper` + `AppInit::recoverI2cBus` handle bus-stuck recovery at boot. All sensors, RTC, and DAC share this bus.

## Conventions

- SPDX license headers on every source file — `GPL-3.0-or-later`, copyright `Volodymyr Papush (21CNCStudio)`. Copy from an existing file when adding new ones.
- Logging goes through `core/Logger.h` macros (`LOGI`, `LOGW`, `LOGE`, `LOGD`). Log level / serial output are gated by `Config::LOG_LEVEL`, `Config::LOG_SERIAL_OUTPUT`, `Config::LOG_SERIAL_SENSORS_OUTPUT`.
- Production code should not `Serial.print` directly outside boot and LVGL port setup.
- When adding a `.cpp` that needs native-test coverage, add it to the `native_test` `build_src_filter` in `platformio.ini` and create a `test/test_<name>/` folder with a Unity test.
- Code style matches the surrounding module — do not reformat unrelated code.
