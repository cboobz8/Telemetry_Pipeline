# Telemetry Pipeline — Phase Guide & Learning Resources

Nov 20, 2026 · @Caleb

## How to use this guide

Each phase below has the same five parts: **goal**, **concepts to learn first**, **tasks by week** (tick them off), **done when**, and **resources**. Work top to bottom; don't start a phase until the previous one meets its "done when".

- **Pace:** about 4 hrs/week, ideally two 2-hour sessions. Start each session by picking *one* unticked task; end it by writing one line on where you stopped.
- **Learn vs. build:** spend roughly the first 25% of each phase on the concepts, then build. If you're stuck on a concept for more than one session, build a small throwaway version of it instead of reading more.
- **Parking lot:** keep a running "later" list in ClickUp for good ideas that aren't in the current phase. Writing them down is enough; you don't have to act on them.
- **Tags:** 🟢 = new skill area, 🔵 = embedded (comfort zone, time-boxed).
- **Companion docs:** `plan.md` (architecture and rationale) and `requirements.md` in the project.

## Phase 0: Design doc and requirements (week 1) 🟢

**Goal:** a short design doc that a senior engineer could review, covering what you're building, what you're not, and why each big choice was made. Writing one is a skill interviewers at Google and Amazon look for directly.

**Concepts to learn first**

- **Design doc structure:** context, goals and non-goals, design, alternatives considered, cross-cutting concerns (security, cost, observability).
- **Functional vs. non-functional requirements,** and why the second kind drives architecture.
- **Schema design with Protobuf:** field numbers, optional fields, and the rules for changing a schema without breaking old readers.
- **MQTT topic design:** hierarchy, wildcards, and keeping device identity in the topic.

**Tasks**

- [ ] Read the design-doc article and the Protobuf language guide (resources below).
- [ ] Finalize `requirements.md`: close the open decisions and confirm every target number.
- [ ] Write `messages.proto`: a `Presence` event, a `Telemetry` summary, a `Health` message, and an envelope carrying `node_id`, `boot_id`, `seq`, `timestamp`, `schema_version`.
- [ ] Define the topic scheme, e.g. `tele/{node_id}/presence`, `tele/{node_id}/telemetry`, `tele/{node_id}/health`, `cmd/{node_id}/config`.
- [ ] Write the design doc (2–4 pages). Include a section listing failure modes: Wi-Fi drops, gateway down, cloud down, duplicate messages, clock not synced.
- [ ] Create the Git repo layout: `firmware/`, `gateway/`, `consumer/`, `infra/`, `proto/`, `docs/`.

**Done when:** the design doc and `.proto` file are committed, and you can explain every box in the architecture diagram without notes.

**Resources**

- [Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/): what goes in one and why.
- [Protocol Buffers language guide (proto3)](https://protobuf.dev/programming-guides/proto3/): syntax and the "updating a message type" rules.
- [HiveMQ MQTT Essentials](https://www.hivemq.com/mqtt/): the best plain-language intro to topics, QoS, retained messages and last will.
- [Google SRE book: Service Level Objectives](https://sre.google/sre-book/service-level-objectives/): how to turn "fast and reliable" into measurable targets.

## Phase 1: Node firmware MVP (weeks 2–3, hard time limit) 🔵

**Goal:** an ESP32 (WROVER-E for development, WROOM-32UE for deployed nodes) node that reads the LD2412 over UART and publishes presence and telemetry to Mosquitto on the Pi. This is familiar ground, so stop at "works reliably"; resist polishing.

**Concepts to learn first**

- **LD2412 serial protocol:** frame header/footer bytes, the periodic report frame, command/ACK frames, entering config mode, engineering mode.
- **ESP-MQTT client:** connect, publish with QoS 1, last will, reconnect behavior.
- **Home Assistant MQTT discovery:** the retained `homeassistant/<component>/<id>/config` message.
- **nanopb:** generating C code from your `.proto`, and setting max sizes in an `.options` file.

**Tasks: week 2 (driver)**

- [ ] On the WROOM-32UE, attach the external antenna before powering up (it has a U.FL connector, no PCB antenna). Wire the LD2412 to UART2 at 115200 baud using the pin map in `firmware/CLAUDE.md` (LD2412 TX → GPIO 32, GPIO 33 → LD2412 RX, LD2412 OUT → GPIO 34); UART0 stays the console. Avoid GPIO 6–11 (flash), 16–17 (PSRAM on the WROVER-E) and strapping pins 0, 2, 5, 12, 15. Use a solid 5 V USB supply.
- [ ] Write the frame parser as a pure C++ class with no ESP-IDF dependencies, fed one byte at a time. Unit-test it on your PC with GoogleTest using captured frames.
- [ ] Add command support: enter/exit config mode, read firmware version, toggle engineering mode, set max distance and sensitivity.
- [ ] Log decoded frames to the serial console and walk around the room to sanity-check them.

**Tasks: week 3 (connectivity)**

- [ ] Wi-Fi + SNTP; define behavior before time sync (hold telemetry, or send with a "time unknown" flag).
- [ ] Boot counter in NVS, in-RAM sequence number; every message carries `(node_id, boot_id, seq)`.
- [ ] Publish presence changes immediately; publish the 30 s telemetry summary encoded with nanopb.
- [ ] Publish discovery config so a presence binary sensor appears in Home Assistant.
- [ ] Last will on `tele/{node_id}/health` so Home Assistant marks the node offline when it drops.
- [ ] Task watchdog, reboot-reason reporting, exponential-backoff reconnect.

**Done when:** the node runs for 48 hours without a crash, survives you power-cycling the router, and presence shows up in Home Assistant.

**Resources**

- [ESPHome LD2412 component](https://esphome.io/components/sensor/ld2412/): what data the radar exposes; its C++ source on GitHub is a good protocol reference to check your parser against.
- Hi-Link's LD2412 serial communication protocol PDF (usually linked from the seller listing or Hi-Link's site): the authoritative frame definitions.
- [ESP-IDF UART driver](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/uart.html) and [ESP-MQTT](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/protocols/mqtt.html) docs.
- [nanopb](https://jpa.kapsi.fi/nanopb/): docs and examples for Protobuf on microcontrollers.
- [Home Assistant MQTT integration](https://www.home-assistant.io/integrations/mqtt/): the discovery section shows the config payload format.

## Phase 2: Learn Go by building the gateway (weeks 4–6) 🟢

**Goal:** a Go service in Docker that subscribes to the node topics, stores every message durably in SQLite, removes duplicates, batches, and forwards upstream (to a stub for now; AWS comes in Phase 4).

**Concepts to learn first**

- **Go fundamentals vs. C++:** no classes (structs + methods + interfaces), errors as return values, garbage collection, modules instead of CMake.
- **Goroutines and channels:** cheap concurrent functions and typed pipes between them. The gateway is naturally a pipeline: receive → store → batch → forward.
- **`context.Context`:** how Go services cancel work and shut down cleanly.
- **Store-and-forward:** write durably first, acknowledge last, and accept that crashes cause resends.
- **SQLite as a queue:** WAL mode, transactions, and why fsync matters for durability.
- **Containers:** images vs. containers, layers, volumes for data that must survive restarts.

**Tasks: week 4 (Go crash course)**

- [ ] Tour of Go, start to finish (about 2 sessions).
- [ ] Learn Go with Tests: fundamentals chapters through concurrency and `select`.
- [ ] Small warm-up: a Go program that subscribes to `tele/#` on your Pi's Mosquitto and prints decoded Protobuf messages.

**Tasks: week 5 (core pipeline)**

- [ ] Project layout: `cmd/gateway/main.go`, `internal/queue`, `internal/forward`, `internal/config`.
- [ ] SQLite queue: `enqueue`, `peek(n)`, `ack(ids)`, with a unique constraint on `(node_id, boot_id, seq)` so duplicates are rejected at insert.
- [ ] Bounded size with a drop-oldest policy and a dropped-message counter.
- [ ] Forwarder goroutine: read a batch, send to a stub upstream (log or HTTP echo), ack on success, back off with jitter on failure.
- [ ] Graceful shutdown on SIGTERM using `context`.
- [ ] Table-driven unit tests for the queue.

**Tasks: week 6 (operability)**

- [ ] Structured logs with the standard `log/slog` package.
- [ ] `/metrics` endpoint: queue depth, enqueued/forwarded/dropped/duplicate counters, forward latency histogram.
- [ ] Multi-stage Dockerfile; `docker-compose.yml` with a volume for the SQLite file.
- [ ] Integration test that starts a throwaway Mosquitto container (Testcontainers), publishes messages, and checks they reach the stub.
- [ ] Chaos check by hand: `docker kill` the gateway mid-stream, restart it, confirm nothing was lost and duplicates were dropped.

**Done when:** you can kill the gateway at any moment and the message count at the stub still matches what the nodes sent.

**Resources**

- [A Tour of Go](https://go.dev/tour/): the official interactive intro.
- [Learn Go with Tests](https://quii.gitbook.io/learn-go-with-tests): learn the language by writing tests; strongest free Go resource for engineers who already code.
- [Go by Example](https://gobyexample.com/): short, runnable snippets to look things up.
- [Effective Go](https://go.dev/doc/effective_go): idioms that make Go code read like Go, not C++.
- [Go Concurrency Patterns: Pipelines and cancellation](https://go.dev/blog/pipelines): exactly the shape of the gateway.
- [Eclipse Paho MQTT Go client](https://github.com/eclipse/paho.mqtt.golang), [modernc.org/sqlite](https://pkg.go.dev/modernc.org/sqlite) (pure Go, no cgo) and [Prometheus Go client](https://github.com/prometheus/client_golang).
- [SQLite write-ahead logging](https://www.sqlite.org/wal.html): why WAL mode suits a queue.
- [Testcontainers for Go](https://golang.testcontainers.org/): real dependencies in integration tests.
- [Docker getting started](https://docs.docker.com/get-started/): images, containers, volumes, Compose.
- AWS Builders' Library: [Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/).

## Phase 3: Cloud foundations (weeks 7–9) 🟢

**Goal:** both clouds set up entirely from Terraform, a hardened Linux VM on Oracle running TimescaleDB and Grafana, reachable only over Tailscale, with backups.

**Concepts to learn first**

- **Infrastructure as code:** declare what should exist; `plan` shows the diff, `apply` makes it so. **State** is Terraform's record of what it created; losing it is painful, so store it remotely.
- **Cloud identity (IAM):** users, roles and policies; the principle of least privilege; never use the root account day to day.
- **Cloud networking basics:** VCN/VPC, subnets, security lists/groups, public vs. private IPs.
- **Linux server basics:** SSH keys, `systemd`, users and groups, package updates, firewalls, logs with `journalctl`.
- **Mesh VPNs:** how Tailscale gives your devices private addresses so nothing needs a public port.

**Tasks: week 7 (accounts and guardrails)**

- [ ] Create the AWS account (free plan). Turn on MFA for root, create an admin IAM user, never use root again.
- [ ] Create an AWS Budget alert at $5 and $20.
- [ ] Create the Oracle Cloud account; set its budget alert too.
- [ ] Install Terraform; work through the HashiCorp "Get Started" tutorial for AWS.
- [ ] Terraform remote state in an S3 bucket (versioning on).

**Tasks: week 8 (the VM)**

- [ ] Terraform the OCI side: VCN, subnet, security list allowing only SSH (and later nothing at all), Ampere A1 VM (2 OCPU / 12 GB, Ubuntu arm64).
- [ ] Harden it: SSH keys only, root login off, automatic security updates, a non-root user in the `docker` group.
- [ ] Note the OCI gotcha: Ubuntu images ship with their own iptables rules, so traffic has to be allowed in *both* the security list and the host firewall.
- [ ] Install Tailscale on the VM, your PC and phone/iPad; then close SSH on the public IP.

**Tasks: week 9 (services)**

- [ ] Docker Compose on the VM: TimescaleDB (volume for data) and Grafana, bound only to the Tailscale interface.
- [ ] Nightly `pg_dump` via a `systemd` timer, uploaded to OCI Object Storage; do one test restore.
- [ ] Terraform the AWS side you'll need next: IoT Core thing, certificate, policy; SQS queue + dead-letter queue; an IAM user limited to that queue for the consumer.
- [ ] Run `terraform destroy` and `apply` on a throwaway resource to prove you can rebuild.

**Done when:** you can open Grafana from your iPad over Tailscale, the VM has no open public ports, and a database restore from backup has worked once.

**Resources**

- [HashiCorp Terraform tutorials](https://developer.hashicorp.com/terraform/tutorials): start with "Get Started – AWS".
- Provider docs: [AWS](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) and [OCI](https://registry.terraform.io/providers/oracle/oci/latest/docs).
- [Oracle Always Free resources](https://docs.oracle.com/en-us/iaas/Content/FreeTier/resourceref.htm): current limits, so your Terraform stays inside them.
- [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html): set this up before anything else.
- [AWS IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html).
- [The Linux Command Line](https://linuxcommand.org/tlcl.php): free book; chapters on permissions, processes and networking are the most relevant.
- [Tailscale docs](https://tailscale.com/kb/): start with the quickstart and "subnet routers" for later home-lab use.
- [Docker Compose docs](https://docs.docker.com/compose/).

## Phase 4: Ingestion path (weeks 10–11) 🟢

**Goal:** real data flowing end to end: node → Mosquitto → gateway → IoT Core → SQS → Go consumer on the VM → TimescaleDB, with no duplicates and bad messages set aside instead of crashing anything.

**Concepts to learn first**

- **Mutual TLS and X.509:** certificates, private keys, certificate authorities; how IoT Core knows it's your gateway.
- **IoT Core rules:** SQL-like statements that pick messages off topics and send them to other services.
- **SQS semantics:** standard queues deliver *at least once* and not always in order. Key ideas are the **visibility timeout** (a received message is hidden, not deleted, until you delete it), **long polling**, batches of up to 10, and a **redrive policy** that moves a message to the dead-letter queue after N failed attempts.
- **Idempotent writes:** `INSERT … ON CONFLICT DO NOTHING` on a unique key turns redelivery into a no-op.
- **Time-series modeling:** hypertables, choosing the time column, continuous aggregates, retention policies. On a hypertable, a unique index must include the time column.

**Tasks: week 10 (cloud path)**

- [ ] Gateway: replace the stub forwarder with an MQTT client to your IoT Core endpoint on port 8883 using the device cert from Phase 3.
- [ ] Publish batches to `gw/{gateway_id}/batch`; IoT policy allows only that topic.
- [ ] IoT rule → SQS action (payload is binary Protobuf, so enable the action's base64 option).
- [ ] Verify with the AWS console's MQTT test client and the SQS "poll for messages" view.
- [ ] Schema migration file: `presence_events`, `telemetry`, `node_health` hypertables with unique keys on `(node_id, boot_id, seq, ts)`.

**Tasks: week 11 (consumer)**

- [ ] Go consumer: long-poll SQS (20 s wait, 10 messages), decode, write the batch in one transaction, then delete those messages from SQS.
- [ ] Undecodable messages: don't delete them; let the redrive policy move them to the DLQ after 3 tries. Log and count them.
- [ ] Graceful shutdown: finish the in-flight batch, then exit.
- [ ] Continuous aggregate: hourly occupied minutes per node. Retention: raw 30 days, aggregates 1 year.
- [ ] First Grafana panels: presence timeline per room, messages per minute.
- [ ] Test: send the same batch twice; row count must not change.

**Done when:** walking into a room produces a row in TimescaleDB within 30 s, and replaying messages never creates duplicates.

**Resources**

- [AWS IoT Core developer guide](https://docs.aws.amazon.com/iot/latest/developerguide/what-is-aws-iot.html): read "Security" (X.509 and policies) and "Rules for AWS IoT".
- [IoT rule SQS action](https://docs.aws.amazon.com/iot/latest/developerguide/sqs-rule-action.html).
- SQS developer guide: [visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html) and [dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html).
- [AWS SDK for Go v2](https://aws.github.io/aws-sdk-go-v2/docs/) and [pgx](https://github.com/jackc/pgx), the standard Go Postgres driver.
- Tiger Data (TimescaleDB) docs: [continuous aggregates](https://www.tigerdata.com/docs/learn/continuous-aggregates) and the [reference](https://www.tigerdata.com/docs/reference) for hypertables and retention.
- [PostgreSQL INSERT … ON CONFLICT](https://www.postgresql.org/docs/current/sql-insert.html).
- AWS Builders' Library: [Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/).

## Phase 5: CI/CD and observability (weeks 12–13) 🟢

**Goal:** every push is tested and built automatically, deploying is one command, and you can see the health of the whole pipeline (and follow a single reading through it) from Grafana.

**Concepts to learn first**

- **CI vs. CD:** CI checks every change automatically; CD gets a checked build onto servers repeatably.
- **Container registries and multi-arch images:** your VM is arm64 and your PC is probably x86, so images must be built for both.
- **Metrics vs. logs vs. traces:** metrics answer "how much and how fast", logs answer "what happened", traces answer "where did *this* request spend its time".
- **The four golden signals:** latency, traffic, errors, saturation.
- **Distributed tracing:** a trace ID created at the gateway and carried inside the message, so the consumer can continue the same trace on the other side of SQS (W3C Trace Context).
- **SLOs and alerting:** alert on symptoms users feel (data late, data missing), not on every internal blip.

**Tasks: week 12 (CI/CD)**

- [ ] GitHub Actions workflow on every PR: `go vet`, `go test ./...`, firmware host tests via CMake/CTest, `terraform fmt -check` and `terraform plan`.
- [ ] On merge to `main`: build multi-arch (amd64 + arm64) images for gateway and consumer with Docker Buildx and push to GHCR.
- [ ] Deploy script: over Tailscale SSH, `docker compose pull && docker compose up -d` on the VM.
- [ ] Branch protection: `main` requires green CI.

**Tasks: week 13 (observability)**

- [ ] Add Prometheus to the VM's Compose stack; scrape the consumer locally and the gateway over Tailscale.
- [ ] Add OpenTelemetry to gateway and consumer; put `traceparent` in the Protobuf envelope; run Jaeger (or Grafana Tempo) in Compose to view traces.
- [ ] Pipeline health dashboard: messages in/out per stage, gateway queue depth, end-to-end lag (now − reading timestamp), DLQ size, consumer errors.
- [ ] Alerts in Grafana: node silent > 10 min, end-to-end lag p99 > 30 s for 5 min, DLQ not empty. Send them to your phone (Grafana's mobile-friendly contact points or a Home Assistant notification).

**Done when:** a PR runs CI on its own, a merge deploys with one command, and you can click from a slow data point on a dashboard to the trace that explains it.

**Resources**

- [GitHub Actions docs](https://docs.github.com/en/actions) and [GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry).
- [Docker multi-platform builds](https://docs.docker.com/build/building/multi-platform/).
- [Prometheus overview](https://prometheus.io/docs/introduction/overview/) and [metric naming best practices](https://prometheus.io/docs/practices/naming/).
- [OpenTelemetry for Go](https://opentelemetry.io/docs/languages/go/) and the [W3C Trace Context spec](https://www.w3.org/TR/trace-context/).
- [Jaeger docs](https://www.jaegertracing.io/docs/latest/).
- [Grafana alerting](https://grafana.com/docs/grafana/latest/alerting/).
- Google SRE book: [Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/) (the four golden signals).

## Phase 6: Scale and reliability (weeks 14–16) 🟢

**Goal:** measured numbers for throughput, latency and data loss under load and under failure, plus at least one bottleneck you found and fixed. This phase is what turns the project into interview stories.

**Concepts to learn first**

- **Load-testing method:** warm up first, change one variable at a time, report percentiles (p50/p95/p99) instead of averages, and record the setup so a run can be repeated.
- **Coordinated omission:** a load generator that waits for slow responses quietly hides latency. Generate load on a fixed schedule instead.
- **Finding bottlenecks:** for every resource (CPU, memory, disk, network, DB connections), check utilization, saturation and errors (the USE method).
- **Queue vs. log:** SQS deletes a message once it's handled and scales without shards; Kinesis keeps an ordered, replayable log per shard with fixed per-shard limits.
- **Chaos engineering:** state what "normal" looks like, break one thing on purpose, check the system recovers without losing data.

**Tasks: week 14 (simulator)**

- [ ] Go fleet simulator: N goroutines, each a fake node with its own `node_id`, `boot_id` and `seq`, publishing on a fixed schedule.
- [ ] Two modes: (a) 1k–10k simulated nodes into Mosquitto to load-test the gateway; (b) many simulated gateways publishing batches straight to IoT Core to load-test the cloud path.
- [ ] Check AWS IoT Core service quotas (connect and publish rates) and estimate the bill before each run; a 1-hour run at 10k messages/30 s costs roughly a dollar in messages.

**Tasks: week 15 (load tests)**

- [ ] Baseline run; record throughput, end-to-end lag p50/p99, CPU and memory per component.
- [ ] Ramp until something breaks; find the bottleneck from dashboards (likely DB inserts).
- [ ] Fix and re-measure, e.g. switch to batched `COPY` (pgx `CopyFrom`), tune batch sizes, run several consumer goroutines.
- [ ] Swap the IoT rule to Kinesis for one test session, repeat the same run, compare latency, ordering and cost. Tear Kinesis down the same day.

**Tasks: week 16 (failure tests)**

- [ ] For each scenario, write the expected result before running it:
  1. Gateway killed mid-batch
  2. Consumer stopped for 1 hour, then restarted (backlog drain time)
  3. Database restarted under load
  4. Internet unplugged at home for 30 minutes
  5. Same batch replayed 100 times
  6. Malformed messages injected
- [ ] For each: count messages sent vs. stored, time to recover, anything unexpected.
- [ ] Write it all into a **Results** section in the repo.

**Done when:** the Results section has a table of scenarios with numbers, and you can describe one bottleneck in a single sentence: what you saw, what caused it, what fixed it, and by how much.

**Resources**

- [The USE method](https://www.brendangregg.com/usemethod.html) (Brendan Gregg): a checklist for finding bottlenecks.
- Gil Tene's talk "How NOT to Measure Latency" (search the title; there are several recordings): coordinated omission and percentiles.
- [Principles of Chaos Engineering](https://principlesofchaos.org/).
- AWS Builders' Library: [Avoiding insurmountable queue backlogs](https://aws.amazon.com/builders-library/avoiding-insurmountable-queue-backlogs/).
- [Amazon Kinesis Data Streams developer guide](https://docs.aws.amazon.com/streams/latest/dev/introduction.html): shards, partition keys and limits.
- [AWS IoT Core quotas](https://docs.aws.amazon.com/general/latest/gr/iot-core.html).
- [PostgreSQL COPY](https://www.postgresql.org/docs/current/sql-copy.html): the fast path for bulk inserts.

## Phase 7: Polish and present (week 17) 🟢

**Goal:** a public repo a hiring manager can understand in two minutes, plus resume bullets and interview stories built from your real numbers.

**Concepts to learn first**

- **README for skimmers:** what it is, a diagram, results, how to run it, in that order.
- **Resume bullets with impact:** "Accomplished X, as measured by Y, by doing Z."
- **Behavioral stories (STAR):** situation, task, action, result. Amazon in particular maps these to its Leadership Principles.

**Tasks**

- [ ] README: one-paragraph summary, architecture diagram (Mermaid renders natively on GitHub), Results table, cost table, "run it yourself" steps.
- [ ] Write-up (blog post or `docs/`): 2–3 trade-offs you made and what the measurements showed, e.g. SQS vs. Kinesis, at-least-once + idempotency, where the gateway runs.
- [ ] 3–4 resume bullets using real numbers from Phase 6.
- [ ] Prepare 3 STAR stories: the bottleneck you fixed, a failure test that surprised you, a design trade-off you'd revisit.
- [ ] Practice a 5-minute system-design walkthrough of the project out loud; then do it again on a whiteboard without notes.
- [ ] Tear down anything you're not keeping running; confirm both cloud bills are near zero.

**Done when:** the repo is public, the resume is updated, and you can walk someone through the system and its numbers in 5 minutes.

**Resources**

- [Creating diagrams on GitHub](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams) (Mermaid in Markdown).
- [Tech Interview Handbook](https://www.techinterviewhandbook.org/): resume, behavioral and system-design prep in one place.
- [Amazon Leadership Principles](https://www.amazon.jobs/content/en/our-workplace/leadership-principles): frame your stories around these for Amazon loops.
- [System Design Primer](https://github.com/donnemartin/system-design-primer): to place your project inside common interview patterns.

## Core reference library

These span the whole project. Read them alongside the phases, a chapter at a time, rather than up front.

| Resource | What it gives you | Best read during |
| --- | --- | --- |
| [Understanding Distributed Systems](https://understandingdistributed.systems/) (Roberto Vitillo) | A short, practical intro to replication, messaging, failure and scaling; the gentlest on-ramp | Phases 2–4 |
| [Designing Data-Intensive Applications](https://dataintensive.net/) (Martin Kleppmann; get the newest edition) | The standard deep reference on storage, replication, stream processing and delivery guarantees | Phases 4–6 |
| [Google SRE book](https://sre.google/sre-book/table-of-contents/) (free online) | SLOs, monitoring, alerting, handling overload | Phases 5–6 |
| [AWS Builders' Library](https://aws.amazon.com/builders-library/) | How Amazon engineers handle retries, queues, timeouts and deployments; doubles as Amazon interview prep | Any time |
| [The Go Programming Language](https://www.gopl.io/) (Donovan & Kernighan) | The thorough Go book once the tutorials feel too shallow | Phases 2–4 |
| [System Design Primer](https://github.com/donnemartin/system-design-primer) | Broad interview-oriented overview of scaling patterns | Phase 7 and job prep |

Also worth knowing about: Martin Kleppmann's free *Distributed Systems* lecture series (University of Cambridge) on YouTube, which pairs well with DDIA.
