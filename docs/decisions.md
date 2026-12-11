# Decision log

Decisions made while planning the project (Nov–Dec 2026), with the reasoning, so later work doesn't re-open them by accident. Add a row whenever a decision changes or a new one is made.

| Date | Decision | Why | Alternatives considered |
|---|---|---|---|
| 2026-11-18 | Build a portfolio project aimed at embedded/distributed SWE roles (Google, Amazon), at about 4 hrs/week | Job-search goal; needs a project with measurable results | Smaller one-off demos |
| 2026-11-19 | **Primary goal is learning skills outside embedded**; firmware is time-boxed | Embedded is already a strength; the gap is backend, cloud, IaC, CI/CD, observability | Firmware-heavy project |
| 2026-11-19 | Sensor: HLK-LD2412 24 GHz mmWave presence radar | Dual purpose (presence for the home + rich telemetry); UART protocol is a good driver exercise | BME280 temperature/humidity (kept as an optional add-on) |
| 2026-11-19 | USB-powered nodes, no low-power mode | Removes deep-sleep complexity; low power already done at work | Battery nodes |
| 2026-11-19 | Home Assistant stays on HA OS on the Pi 4B; Mosquitto add-on is the local broker | Migrating now would be redone when the home lab exists; HA OS restores into a VM later | Move HA to Docker now |
| 2026-11-19 | Gateway runs in Docker on the dev PC until the home lab exists | HA OS can't run arbitrary containers easily; moving later is simple | HA add-on |
| 2026-11-19 | Mixed cloud: AWS IoT Core + SQS for ingestion, Oracle Always Free Arm VM for TimescaleDB + Grafana | Near-zero cost; AWS matches Amazon target; two providers is extra learning | All-AWS (~$10–20/month after credits) |
| 2026-11-19 | SQS for normal operation; Kinesis only during load tests | A Kinesis shard bills hourly even when idle; comparing both is a learning goal | Kinesis full-time |
| 2026-11-19 | Consumer runs on the Oracle VM and pulls from SQS | No inbound ports exposed; teaches pull-based consumers | Lambda writing to the DB over the internet |
| 2026-11-19 | Delivery is at-least-once; every message carries `(node_id, boot_id, seq)` and writes are idempotent | Standard, simple, testable; exactly-once is costly and fragile | Exactly-once delivery |
| 2026-11-19 | Home Assistant light automations are **out of scope** for the plan | Personal reward after the project is finished | Phase 1 milestone |
| 2026-11-20 | Go for the gateway and consumer | New language with strong concurrency model; widely used in cloud infra | Python (easier, weaker signal), Java/Kotlin (Amazon-heavy) |
| 2026-11-20 | ESP32-WROOM-32UE boards (4 on hand) instead of ESP32-S3 | Already owned; S3's advantages don't matter here. Trade-off: no built-in USB JTAG, needs external antennas | ESP32-S3 |
| 2026-12-10 | Monorepo: `firmware/`, `proto/`, `gateway/`, `consumer/`, `infra/`, `docs/` | One shared Protobuf schema, one CI, one link for the resume | Repo per component |
| 2026-12-11 | Home Assistant host is now a Raspberry Pi 5 (replaces the Pi 4B in the 2026-11-19 row) | Hardware upgrade; still HA OS with the Mosquitto add-on | — |
| 2026-12-11 | Develop on an ESP32-WROVER-E; deploy on WROOM-32UE. One binary for both, no PSRAM use | WROVER-E is the board on the bench; keeping the firmware module-agnostic avoids two builds | Separate sdkconfig per module |
| 2026-12-11 | LD2412 on UART2: RX=GPIO 32, TX=GPIO 33, OUT=GPIO 34 | Free on both modules: avoids flash (6–11), PSRAM (16–17 on WROVER) and strapping pins; 34 is input-only, which suits OUT | GPIO 16/17 (PSRAM conflict), GPIO 25/26 (also fine; 32/33 keeps 25/26 free for I²C or a BME280) |

## Still open
- Make the repo public at the end (Phase 7)? Leaning yes, not confirmed.
- Add a BME280 to the nodes?
