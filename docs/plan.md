# Embedded-to-Cloud Telemetry Pipeline — Implementation Plan (v2)

Updated 2026-11-19: switched to LD2412 sensors, a mixed AWS + Oracle cloud, and a plan weighted toward skills outside embedded.

## Goals
1. A running pipeline: LD2412 presence nodes → local MQTT → gateway → AWS ingestion → TimescaleDB + Grafana.
2. **Primary goal: learn skills outside embedded.** These are backend services, Linux/cloud operations, infrastructure as code, CI/CD, observability, distributed-systems design and load testing.
3. About 4 hrs/week, finished in about 17 weeks. Firmware is your comfort zone, so it gets a fixed time limit.

## Architecture
```
[LD2412 + ESP32 nodes (WROVER-E / WROOM-32UE)]  C++ / ESP-IDF, USB power
   | MQTT (LAN)
   v
[Pi 5: Home Assistant OS + Mosquitto add-on]
   |-- fast path: presence -> Home Assistant (local only)
   | slow path: telemetry
   v
[Gateway service]  Go, Docker; dev PC now, home lab later
   SQLite store-and-forward, dedupe, batching, Prometheus metrics
   | MQTT over mTLS
   v
[AWS]  IoT Core -> Rule -> SQS (+ dead-letter queue)        (Kinesis only during load tests)
   | consumer long-polls SQS (outbound only, no open ports)
   v
[Oracle Always Free Arm VM, 2 OCPU / 12 GB]  Docker Compose
   Go consumer -> TimescaleDB -> Grafana (reached over Tailscale)
```
Infra as code: Terraform with both the AWS and OCI providers. CI/CD: GitHub Actions builds the containers and pushes them to GHCR.

## Why these choices (learning-weighted)
| Choice | Pick | Skill it builds |
|---|---|---|
| Gateway + consumer language | **Go** | New language; goroutines/channels concurrency; idiomatic network services (heavily used in cloud infra) |
| Message queue | SQS now, Kinesis in load tests | Queue vs. log semantics; you'll measure the difference yourself |
| Consumer placement | On the Oracle VM, pulling from SQS | Pull-based consumers; no inbound attack surface; cross-cloud networking |
| Hosting | Self-managed Linux VM | Server hardening, Docker Compose, backups, TLS, VPN (Tailscale) |
| IaC | Terraform, two clouds | Providers, state, modules, plan/apply discipline |
| Observability | Prometheus metrics + OpenTelemetry traces | Following one message across 5 hops; SLOs |

Alternatives worth knowing: Python is faster to learn but gives a weaker concurrency/systems signal. Java/Kotlin is Amazon's dominant language and could be a later rewrite of the consumer.

## Phases
Tags: 🟢 = new skill area, 🔵 = embedded (comfort zone, time-boxed)

### Phase 0: Design doc and requirements (week 1) 🟢
- Finalize `requirements.md`. Write a design doc: goals/non-goals, architecture, alternatives, failure modes, cost.

### Phase 1: Node firmware MVP (weeks 2–3, hard time limit) 🔵
- LD2412 UART driver in C++ (frame parsing, config commands, engineering mode). Use ESPHome's `ld2412` source as a reference.
- MQTT to Mosquitto; Home Assistant discovery for the presence binary sensor; presence on/off published immediately.
- 30 s telemetry summary: state, distances, energies, RSSI, heap, uptime, reboot reason.
- **Milestone: presence shows up in Home Assistant.** Polish later only if needed.

### Phase 2: Learn Go by building the gateway (weeks 4–6) 🟢
- Week 4: Go basics (Tour of Go, modules, testing, error handling, goroutines/channels).
- Gateway: subscribe → validate → SQLite durable queue → batch → forward → ack/delete. Dedupe on (node, boot_id, seq). Bounded queue with counted drops.
- Expose a `/metrics` endpoint (Prometheus client), set up structured logging, package with Docker Compose.
- Table-driven unit tests; an integration test against a throwaway Mosquitto container.

### Phase 3: Cloud foundations (weeks 7–9) 🟢
- Create the AWS account now (starts the 6-month free-plan clock) and the Oracle account. Set billing alarms first.
- Terraform: OCI VM + networking/security lists; AWS IoT Core thing/cert/policy, rule, SQS + DLQ, IAM user for the consumer.
- Linux hardening on the VM: SSH keys only, firewall, automatic security updates, non-root Docker, Tailscale.
- Docker Compose: TimescaleDB + Grafana; nightly `pg_dump` backup to OCI Object Storage.

### Phase 4: Ingestion path (weeks 10–11) 🟢
- Go consumer: SQS long-poll, batch decode, idempotent upsert, delete-on-success, visibility timeouts, poison messages to the DLQ.
- Schema design: hypertables, unique keys including time, continuous aggregates (hourly occupancy per room), retention policies.
- Gateway connects to IoT Core with mTLS. Run end to end.

### Phase 5: CI/CD and observability (weeks 12–13) 🟢
- GitHub Actions: lint/test Go, build firmware host tests, build multi-arch images (arm64!) → GHCR, `terraform plan` on PRs.
- Deploy: pull new images on the VM (start with a simple script; GitOps later).
- OpenTelemetry: trace ID carried in the message so one reading's path from gateway through SQS, consumer and DB shows up in a trace view.
- Grafana: pipeline health dashboard (queue depth, lag, DLQ count, consumer errors), SLOs and alerts.

### Phase 6: Scale and reliability (weeks 14–16) 🟢, the interview payoff
- Fleet simulator in Go: 10k goroutine "nodes" publishing to IoT Core.
- Load tests: SQS vs. Kinesis throughput/latency/cost; find and fix the first bottleneck (likely DB inserts → batching/COPY).
- Fault injection: kill the gateway mid-write, stop the consumer for an hour, restart the DB, duplicate floods, cloud outage → verify zero loss.
- Record numbers in a Results section. Tear down Kinesis afterward.

### Phase 7: Polish (week 17) 🟢
- README with diagram, results tables, cost breakdown; a short write-up on 2–3 trade-offs; resume bullets with metrics.

### Stretch
- Home lab: move the gateway + DB there; k3s (lightweight Kubernetes) with Helm charts.
- Signed firmware updates over the air with rollback; remote radar config through a device shadow.
- Rewrite the consumer in Java/Kotlin for Amazon-specific practice.

## Expected cost
- AWS (IoT Core + SQS): cents per month; Kinesis only during load tests (~$0.015/shard-hour).
- Oracle Always Free VM: $0 (2 OCPU / 12 GB limit since June 2026).
- Billing alarms on both clouds before anything else.

## Hardware
- 2–3 HLK-LD2412 (ordered), ESP32-WROVER-E (development board) and 4 ESP32-WROOM-32UE boards (on hand; need external U.FL antennas), quality 5 V USB supplies. Optional BME280.
