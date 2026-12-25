Linux Device Diagnostics & Telemetry Agent

A Rust agent that collects Linux telemetry from `/proc` and `/sys` and publishes it to an MQTT (Message Queuing Telemetry Transport) broker, reliably, even through network outages.

This is a learning project. The developer owns the design. Full spec: `docs/project-spec.md`.

## Environment

Ubuntu 26.04.1 LTS ARM64 (aarch64), kernel 7.0, running in a UTM virtual machine. Code must build and run there.

## Current scope (until 31 Dec 2026)

In order: system collector, process collector, message schema and MQTT publish, persistent buffer with retry, receiver deduplication, broker-kill test, README. Network and device collectors come later. Do not start them unless asked.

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

- **Sprint mode (default):** implement the smallest useful increment, run the checks, then explain briefly: what it does, which OS interfaces it uses, what can fail, how it is tested.
- **Learning mode (when the developer says so):** explain the concept first, propose a small design, wait for approval, then implement.

## Explaining to the developer

- Keep answers short. Show an example first, then the theory.
- Where it helps, give one distributed-systems and one kernel or operating-system example per concept.
- Spell out each abbreviation the first time.
- One step at a time: state the command and the expected result, then wait.
- Call out scope creep explicitly. Say when you are unsure.

## Layout (create files only when needed)

- `src/lib.rs`: library; `src/main.rs`: thin CLI only
- `src/collectors/`: system, process, network, device
- `src/telemetry/`, `src/delivery/`, `src/receiver/`
- `tests/`: integration tests; `docs/`: spec and `docs/architecture-decisions/NNN-title.md`

## Rules

- **Ask before:** adding a dependency outside the approved list, changing architecture, introducing threads or async, using `unsafe`, or touching anything in "Out of scope".
- **Approved dependencies:** `serde`, `serde_json`, `thiserror`. The MQTT client is undecided: propose options with trade-offs first.
- Prefer the standard library. Explain why any new crate is needed.
- Parse `/proc` and `/sys` text in pure functions that take `&str`, so they can be unit-tested with fixture strings. Keep file reading separate.
- Collectors must tolerate processes that disappear and unreadable sysfs attributes: return per-item errors, never crash the agent.
- No `unwrap()` or `expect()` outside tests and startup. Errors carry context (path, operation).
- Every `unsafe` block needs a `// SAFETY:` comment stating the invariant. Default: no `unsafe`.
- Every queue and buffer is bounded. State the limit.
- Every retry loop has a maximum backoff plus jitter, and a test with the broker stopped.
- MQTT QoS (Quality of Service) 1 means at-least-once. Never claim exactly-once; use message IDs and receiver-side deduplication.
- Never invent benchmark or test results. Record measured results in `docs/`.
- Do not modify unrelated modules. Do not overwrite existing work without saying why.
- Record significant decisions with their reasoning in `docs/architecture-decisions/`.

## Out of scope (needs explicit approval)

Kernel modules, device drivers, GPU, Kubernetes, cloud infrastructure, dashboards, fleet management, C/C++ or FFI (foreign function interface), microservice splits.

## Git

Small commits, one concern each, imperative messages. Run the checks first. Never commit `target/` or secrets. Do not push or force-push unless asked.