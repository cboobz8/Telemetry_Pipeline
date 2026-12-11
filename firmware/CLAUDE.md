# Firmware (ESP-IDF, C++17)

- Target: `esp32` (ESP32-WROVER-E for development, ESP32-WROOM-32UE for deployed nodes). Set once with `idf.py set-target esp32`. The same binary must run on both: don't depend on PSRAM.
- LD2412 pin map (UART2, 115200 8N1), valid on both modules:

  | Signal | ESP32 GPIO | LD2412 pin | Notes |
  |---|---|---|---|
  | UART2 RX | 32 | TX | |
  | UART2 TX | 33 | RX | |
  | Presence OUT | 34 | OUT | Input-only pin, no internal pull; optional hardware fallback (N7) |

  Pins come from Kconfig defaults, not hard-coded constants. GPIO 16/17 (the usual UART2 pins) are taken by PSRAM on the WROVER-E.
- Structure: `main/` holds app wiring only; reusable code lives in `components/` (e.g. `components/ld2412/`).
- The LD2412 frame parser is a pure C++ class fed one byte at a time, with no ESP-IDF includes. Host tests live in `test/host/` (GoogleTest, fetched by CMake).
- Wi-Fi credentials and the MQTT broker URI come from `idf.py menuconfig` (Kconfig), never hard-coded or committed. Commit `sdkconfig.defaults`, not `sdkconfig`.
- Every published message carries `(node_id, boot_id, seq)`. `boot_id` is a counter in NVS incremented at boot; `seq` lives in RAM.
- Presence changes publish immediately; telemetry summaries every 30 s; last will on `tele/{node_id}/health`.
- Reference for the radar protocol: Hi-Link's LD2412 serial protocol PDF, cross-checked against ESPHome's `ld2412` component source.
