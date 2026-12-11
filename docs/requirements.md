# Requirements (draft v0.2)

Status: decided items are marked ✅; open items are marked ❓.

## Context
- ✅ Sensor: HLK-LD2412 24 GHz mmWave presence radar (UART, 115200 baud default) on ESP32 nodes (ESP32-WROVER-E for development, ESP32-WROOM-32UE with external antenna), USB-powered. No low-power mode.
- ✅ Dual purpose: (1) presence for Home Assistant light automations, (2) telemetry source for the cloud pipeline.
- ✅ Home Assistant stays as-is on the Raspberry Pi 5. No migration until the home lab exists.
- ❓ Optional BME280 on the same node for environmental data (cheap, I²C, adds a second data type).

## Two data classes
| Class | Examples | Path | Priority |
|---|---|---|---|
| Events (fast path) | presence on/off, target state changes | Node → local MQTT → Home Assistant | Latency |
| Telemetry (slow path) | periodic target distance/energy, engineering-mode gate energies, light level, node health | Node → local MQTT → gateway → cloud | Completeness, cost |

## Functional requirements
- F1 ✅ Node publishes presence state changes immediately (no batching).
- F2 ✅ Node publishes a telemetry summary every 30 s (state, distances, energies, uptime, RSSI, heap, reboot reason).
- F3 ✅ Engineering-mode gate energies are sampled at a lower rate (e.g., 1 snapshot/min), or on demand for tuning.
- F4 ✅ Sensors appear in Home Assistant automatically via MQTT discovery.
- F5 ✅ Node exposes radar config (sensitivity per gate, max distance, timeout) as remotely settable parameters.
- F6 ✅ Gateway forwards telemetry to the cloud with store-and-forward buffering.
- F7 ✅ Cloud stores telemetry and provides dashboards plus offline/anomaly alerts.

## Non-functional requirements
| ID | Requirement | Target |
|---|---|---|
| N1 | Presence → light on (local path) | p95 < 300 ms; never depends on internet or cloud |
| N2 | Telemetry visible in cloud dashboards | p99 < 30 s |
| N3 | Node offline buffer | ≥ 1 h of telemetry in RAM/flash |
| N4 | Gateway offline buffer (cloud outage) | ≥ 24 h |
| N5 | Data loss | Zero in tested failure scenarios; drops counted, never silent |
| N6 | Node reliability | Watchdog-protected; auto-reconnect; reboot reason reported |
| N7 | Fail-safe lighting | If firmware or Wi-Fi fails, lights must not get stuck on or off (HA automation timeout, optional LD2412 OUT-pin fallback) |
| N8 | Security | mTLS per cloud identity; least-privilege topic policies; no secrets in git |
| N9 | Retention | Raw 30 days; hourly rollups 1 year |
| N10 | Scale test | 10,000 simulated nodes against the cloud path |
| N11 | Cost | ❓ target < $5/month steady state; billing alarm required |

## Open decisions
- ❓ Cloud provider and storage host (see cost comparison in chat 2026-11-19).
- ❓ Where the gateway service runs before the home lab exists (dev PC in Docker vs. HA add-on).
- ❓ Add a BME280 or not.
