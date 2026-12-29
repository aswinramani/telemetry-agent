# Linux Device Diagnostics & Telemetry Agent

A Rust agent that collects Linux telemetry from `/proc` and `/sys` and publishes it to an MQTT (Message Queuing Telemetry Transport) broker, reliably, even through network outages.

This is a learning project. The developer owns the design and must be able to explain and defend it.

## Source documents

- `docs/project-spec.md`: scope, requirements (FR-01 to FR-09), failure scenarios, milestones, completion criteria.
- `docs/architecture.md`: the four layers, module layout, dependency direction.
- `docs/tech-design.md`: technology choices, delivery semantics, testing, engineering principles.

This file summarises them. If it disagrees with them, the documents in `docs/` win; point out the conflict.

## Environment

Ubuntu 26.04.1 LTS ARM64 (aarch64), kernel 7.0, running in a UTM virtual machine. Code must build and run there.

## Current scope (until 31 Dec 2026)

| Target date | Milestone | Done when |
|---|---|---|
| 26 Dec | Repository and system collector | Parsers pass fixture tests and real VM values are collected |
| 27 Dec | Process collector | Processes are collected and process-exit races are handled |
| 28 Dec | Message schema and MQTT publishing | Valid JSON reaches a local Mosquitto subscriber |
| 29 Dec | Persistent buffer and retry | Messages survive an agent restart while the broker is down |
| 30 Dec | Receiver deduplication and broker failure testing | Duplicate handling and delivery behaviour are demonstrated |
| 31 Dec | README and documentation | Architecture, guarantees, limitations and test results are written up |

Correctness and understanding come before the dates.

Deferred, do not start unless asked: network and device collectors, automotive ECU (Electronic Control Unit) integration, CAN (Controller Area Network), UART (Universal Asynchronous Receiver-Transmitter) and SPI (Serial Peripheral Interface) devices.

## Architecture

| Layer | Module | Responsibility | Must not |
|---|---|---|---|
| L1 Linux | `l1_linux` | Read and parse `/proc` and `/sys` | Calculate telemetry, serialize, know about MQTT |
| L2 Collectors | `l2_collectors` | Interpret readings, calculate metrics | Format output, serialize, publish |
| L3 Model | `l3_model` | Data types, units, message contract, schema version | Contain logic, Linux paths or MQTT details |
| L4 Output | `l4_output` | Serialize, buffer, publish, retry, track delivery | Access Linux telemetry interfaces |

- A thin orchestrator coordinates sampling, message construction, delivery and shutdown.
- L2 uses L1 and produces L3 types. L4 consumes L3 types. L1 depends on no other layer.
- The receiver is a separate application, outside the four layers.
- One Cargo package. Simple synchronous execution to start with.

## Layout (create files only when needed)

```text
src/
├── main.rs          # thin entry point
├── cli.rs
├── agent.rs         # orchestrator
├── l1_linux/        # procfs/ (cpu, memory, process), sysfs/ (network, device)
├── l2_collectors/   # system, process, network, device
├── l3_model/        # telemetry, cpu, memory, process, network
└── l4_output/       # json, mqtt
tests/               # integration tests
docs/                # spec, design, architecture-decisions/NNN-title.md
```

Where the receiver's code lives is not decided. Ask before adding it.

## Telemetry

| Metric | Source |
|---|---|
| CPU (Central Processing Unit) utilisation | `/proc/stat`, from the difference between two readings |
| Memory total, available, used | `/proc/meminfo` |
| Uptime | `/proc/uptime` |
| Load averages | `/proc/loadavg` |
| Process ID, parent ID, name, state | `/proc/[pid]/stat` |
| Process memory | `/proc/[pid]/status` |

Each message is JSON (JavaScript Object Notation) with `device_id`, `message_id`, `timestamp`, `sequence`, `schema_version` and `metrics`. See the example in `docs/project-spec.md`; exact Rust types are decided during implementation.

- Sequence numbers stay monotonic across restarts, using persistent state.
- Missing measurements are represented explicitly, never as zero.

## CLI (command-line interface)

Support one-shot collection, periodic collection with a configurable interval, JSON output for local diagnostics, and MQTT delivery. No configuration frameworks, dashboards or HTTP APIs.

## Delivery and reliability

- Publish with MQTT QoS (Quality of Service) 1, which is at-least-once. Never claim exactly-once.
- The receiver validates messages and rejects already-processed message IDs.
- Keep these events distinct and document what is guaranteed for each: message creation, local persistence, publish, broker acknowledgement, receiver processing, deduplication.
- While the broker or network is down, keep collecting, persist messages, reconnect and resume.
- Every queue and buffer is bounded. State the limit, and document and test the full-buffer policy.
- Every retry loop has a maximum backoff plus jitter, and a test with the broker stopped.
- On shutdown, do not needlessly lose messages already in the delivery pipeline.

## Dependencies

- Approved: `serde`, `serde_json`, `thiserror`.
- The MQTT client is undecided. Before proposing one, compare API (Application Programming Interface) design, QoS support, reconnection, persistence integration, runtime requirements and maintenance.
- Do not use `sysinfo`: reading `/proc` and `/sys` directly is a learning goal.
- Prefer the standard library. Explain why any new crate is needed.

## Coding rules

- Parse `/proc` and `/sys` text in pure functions that take `&str`. Keep file reading separate.
- Collectors tolerate disappearing processes, permission errors and unreadable attributes: return per-item errors, never crash the agent.
- No `unwrap()` or `expect()` outside tests and startup. Errors carry context (path, operation).
- Default: no `unsafe`. Any approved `unsafe` block needs a `// SAFETY:` comment stating the invariant.
- No unnecessary abstractions. No silent failure handling.
- Do not modify unrelated modules. Do not overwrite existing work without saying why.

## Testing

- Unit tests per layer, using fixtures and invariants, never exact live values. Cover malformed input, missing files and permission failures.
- At least one end-to-end test: read real Linux data, collect, build the message, serialize, validate.
- Keep broker-dependent tests separate, with Mosquitto as a stated prerequisite.
- Run the failure scenarios in `docs/project-spec.md` section 7. Record expected behaviour, observed behaviour and limitations.
- Measure CPU use, memory use, sampling duration, delivery latency, and behaviour under load and rising process counts. Never invent results. Record measurements in `docs/`.

## Commands

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo build --release
```

Local broker (install: `sudo apt install mosquitto mosquitto-clients`). Ubuntu starts it as a service on port 1883:

```bash
systemctl status mosquitto
sudo systemctl stop mosquitto    # stop it for the broker-down test
sudo systemctl start mosquitto
```

Before saying a task is done, run fmt, clippy and test. Never claim a test passed unless you ran it.

## Working modes

For significant changes: state the problem, compare approaches, explain the decision, get approval, implement, then review what the tests do and do not establish.

- **Sprint mode (default):** implement the smallest useful increment, run the checks, then explain briefly: what it does, which OS (operating system) interfaces it uses, what can fail, how it is tested.
- **Learning mode (when the developer says so):** explain the concept first, propose a small design, wait for approval, then implement.

For small, already-approved tasks, guide one step at a time:

- State the command or change.
- Explain what it does, covering every command or line of code in the step. This is mandatory, however small the step. Explain each option, flag and symbol (such as `-p` or `>`) separately.
- Show the expected result.
- Wait for the developer's feedback before proceeding.

Never provide large blocks of implementation code without first ensuring the developer understands the design.

## Explaining to the developer

- Keep answers short. Show an example first, then the theory.
- Where it helps, give one distributed-systems and one kernel or operating-system example per concept.
- Spell out each abbreviation the first time.
- One step at a time: state the command and the expected result, then wait.
- Call out scope creep explicitly. Say when you are unsure.

## Ask before

Adding a dependency outside the approved list, changing architecture, introducing threads or async, using `unsafe`, or touching anything out of scope.

Record significant decisions and their reasoning in `docs/architecture-decisions/`.

## Out of scope (needs explicit approval)

Kernel modules, device drivers, GPU (Graphics Processing Unit), Kubernetes, cloud infrastructure or deployment, dashboards, fleet management, C/C++ or FFI (foreign function interface), microservice splits.

## Git

Small commits, one concern each, imperative messages. Run the checks first. Never commit `target/` or secrets. Do not push or force-push unless asked.
