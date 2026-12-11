# Telemetry Pipeline

Personal portfolio project: HLK-LD2412 mmWave presence sensors on ESP32 nodes → local MQTT → Go gateway → AWS IoT Core → SQS → Go consumer → TimescaleDB + Grafana.

## Why this project exists
- Main goal is **learning skills outside embedded**: Go, Linux/cloud ops, Terraform, CI/CD, observability, distributed-systems design, load testing.
- I'm an experienced embedded C++ developer (drivers, RTOS, CMake). I'm new to Go, cloud, and backend services.
- For firmware: work at a normal senior-engineer pace.
- For Go, cloud, and infra: explain the *why* behind patterns, relate them to embedded concepts where it helps, and prefer guiding me through changes over writing large amounts of code for me unless I ask.

## Docs (read these for context)
- `docs/plan.md`: architecture and the reasoning behind each choice
- `docs/requirements.md`: functional and non-functional requirements
- `docs/phase-guide.md`: phase-by-phase tasks, "done when" criteria, and learning resources
- `docs/decisions.md`: decisions already made and why; don't re-open these without a reason, and add a row when one changes

## Current phase
Phase 1: node firmware MVP (time-boxed to 2 weeks). See `docs/phase-guide.md`.

## Repo layout
- `firmware/`: ESP-IDF project (C++17), target `esp32` (ESP32-WROVER-E and ESP32-WROOM-32UE)
- `proto/`: Protobuf schemas shared by firmware (nanopb) and Go services
- `gateway/`: Go service, runs in Docker on my PC (later a home lab)
- `consumer/`: Go service, runs in Docker on an Oracle Cloud Arm VM
- `infra/`: Terraform for AWS and Oracle Cloud
- `docs/`: planning docs, design doc, results

## Hardware facts
- ESP32-WROVER-E and ESP32-WROOM-32UE: external U.FL antenna; LD2412 on UART2 at 115200 baud; UART0 is the console. Pin map is in `firmware/CLAUDE.md`.
- Avoid GPIO 6–11 (flash), 16–17 (PSRAM on the WROVER-E) and strapping pins 0, 2, 5, 12, 15.
- Home Assistant OS on a Raspberry Pi 5 with the Mosquitto add-on is the local MQTT broker.

## Conventions
- Firmware logic (frame parsing, encoding, state) must not depend on ESP-IDF headers, so it can be unit-tested on the host with GoogleTest. Hardware access goes behind small interfaces.
- Every message carries `(node_id, boot_id, seq)`; delivery is at-least-once and every consumer must be idempotent.
- Go: standard library first, `log/slog` for logging, table-driven tests, `context` for cancellation.
- Cloud resources are created only through Terraform in `infra/`, never by hand.

## Commands
- Firmware build/flash/monitor: `cd firmware && idf.py build flash monitor`
- Firmware host tests: `cmake -S firmware/test/host -B build/host && cmake --build build/host && ctest --test-dir build/host`
- (Go and Terraform commands get added here as those phases start.)

## Never
- Commit secrets: certificates, private keys, Wi-Fi passwords, AWS credentials, `*.tfstate`.
