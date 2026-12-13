# esp32c6-matter-plug

A Tuya CB2S plug (no energy metering) with its module replaced by a XIAO ESP32-C6. Two Matter-over-Thread (FTD, always on) endpoints: **1** On/Off Plug-in Unit (relay), **2** Occupancy Sensor (LD2410 radar wired in separately). Reverse-engineering notes are in README.md and `docs/`.

```sh
source ~/.espressif/v6.1/esp-idf/export.sh && idf.py set-target esp32c6 && idf.py build
idf.py build -- -DCMAKE_JOB_POOLS="compile=4;link=1"   # if LTO gets OOM-killed
python3 tools/spake2p_verifier.py <passcode>           # per-device pairing code → main/chip_project_config.h
```

Built from `esp32h2-matter-plug`'s pre-H2 history (CB2S wiring, commissioning; its metering code was deliberately removed) and `esp-demo-matter` (radar, `ld2410_bridge.cpp` copied verbatim, the occupancy patch).

## Occupancy depends on a patch inside `managed_components/`
`OccupancySensing` is code-driven, and its `SetOccupancy()` lives in a file-local map with no accessor ([esp-matter#1738](https://github.com/espressif/esp-matter/issues/1738), still present in 1.6). The root `CMakeLists.txt` appends `patches/esp_matter_occupancy_accessor.cpp.in` to esp_matter's `occupancy_sensing/integration.cpp` **after** `project()` (that call is what fetches the component; patching earlier is a silent no-op). It is idempotent and fails the configure loudly. Re-check the upstream issue before bumping esp_matter. `matter_report_occupancy()` must schedule onto the Matter thread (`ScheduleLambda`), because the radar task can't touch cluster state.

## Pins and hardware
- `main/board_pins.h` is the truth. Button = pad RX1/P10 (really the button, per the schematic), LED P8, relay P26, radar on D1/D2.
- **D6/D7 (GPIO16/17) are console UART0**: claiming them crash-loops boot.
- The radar gets no configuration and no warm-up. Flicker is smoothed by `RADAR_NO_ONE_WINDOW_S`. Presence never drives the relay (that's for HA automations), and a missing radar isn't fatal.
- **Never connect USB while on mains.** On USB power the relay won't click, so the onboard LED (GPIO15) is the only feedback.

## Data model choices (deliberate)
- `start_up_on_off = nullable<uint8_t>()` restores the previous relay state at power-up. esp_matter's default 0 means "come up Off".
- Occupancy: `occupancy_sensor_type` = `kPir` (what HA expects; the legacy enum has no radar value), `feature_flags` = `kRadar` (`create()` asserts without a recognised bit).
