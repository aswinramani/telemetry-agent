# Technical Design Discussions

**Project:** Linux Device Diagnostics & Telemetry Agent  
**Language:** Rust  
**Target platform:** Linux ARM64 initially  
**Status:** Agreed design baseline; implementation decisions remain subject to review.

---

## 1. Project Objective

Build a Linux system and device diagnostics agent in Rust that collects operating-system telemetry and reliably delivers it to an MQTT consumer, including during temporary network failures.

The project is intended to demonstrate practical understanding of:

- Linux userspace and kernel interfaces.
- Processes, memory and system resources.
- Rust systems programming.
- Networking and asynchronous communication where justified.
- Reliable message delivery and distributed-systems behaviour.
- Performance measurement and failure handling.

The objective is not merely to collect system statistics. It is to build a reliable Linux application with clearly defined responsibilities and measurable engineering properties.

## 2. Initial Telemetry Collection Scope

The initial implementation focuses on two collectors.

### 2.1 System collector

| Metric | Linux source |
|---|---|
| CPU utilisation | `/proc/stat` |
| Memory usage | `/proc/meminfo` |
| System uptime | `/proc/uptime` |
| Load average | `/proc/loadavg` |

CPU utilisation must be calculated using differences between successive cumulative CPU counter readings.

### 2.2 Process collector

| Metric | Linux source |
|---|---|
| Process ID | `/proc/[pid]` |
| Parent process ID | `/proc/[pid]/stat` |
| Process name | `/proc/[pid]/stat` |
| Process state | `/proc/[pid]/stat` |
| Memory information | `/proc/[pid]/status` |

The process collector must tolerate processes disappearing during enumeration and handle permission-related failures.

### 2.3 Future collectors

The following are planned extensions, not part of the initial implementation scope:

- Network interface telemetry through `/sys/class/net`.
- Device and hardware metadata through `/sys`.
- Additional device-specific telemetry sources.

## 3. Four-Layer Architecture

The application will use four logical layers.

| Layer | Name | Responsibility |
|---|---|---|
| L1 | Linux | Linux interfaces, filesystem access and parsing |
| L2 | Collectors | Telemetry interpretation and calculations |
| L3 | Model | Typed data structures and contracts |
| L4 | Output | Serialization and message delivery |

Detailed responsibilities and dependency direction are defined in `architecture.md`.

The initial implementation will use a single Rust package with modular boundaries. Extracting the model into an independent crate can be considered later if reuse justifies it.

A thin application orchestrator will coordinate sampling and delivery without introducing another data-processing layer.

## 4. Telemetry Data Model

L3 is strictly a data-model and contract layer.

It defines structures such as:

- `CpuTelemetry`
- `MemoryTelemetry`
- `ProcessTelemetry`
- `SystemTelemetry`
- `TelemetryMessage`

The model should define:

- Field names and types.
- Units of measurement.
- Optional values.
- Timestamps.
- Message identifiers.
- Sequence numbers.
- Schema version.

It must not contain Linux filesystem access, collector calculations or MQTT implementation details.

Missing or unavailable measurements must be represented explicitly rather than silently converted to zero.

The model should remain independent of the telemetry source so future Linux, embedded-device, ECU or IoT collectors can produce compatible telemetry structures.

## 5. Message Format

The initial message contract will follow this general structure:

```json
{
  "device_id": "linux-device-001",
  "message_id": "unique-message-id",
  "timestamp": "2026-12-19T10:00:00Z",
  "sequence": 105,
  "schema_version": 1,
  "metrics": {
    "cpu_usage_percent": 23.5,
    "memory_used_bytes": 4294967296,
    "system_uptime_seconds": 86400
  }
}
```

This is an illustrative contract. The exact Rust structures and serialization details will be finalized during implementation.

Sequence numbers should remain monotonic across agent restarts, subject to the persistence mechanism we select.

## 6. CLI and Application Behaviour

The application should initially support:

- One-shot telemetry collection.
- Periodic telemetry collection.
- Configurable sampling interval.
- Machine-readable JSON output for local diagnostics and testing.
- MQTT delivery as part of the telemetry delivery workflow.

The CLI should remain simple.

We should avoid introducing configuration frameworks, dashboards, HTTP APIs or unnecessary runtime complexity during the initial implementation.

## 7. Dependencies and Technology Choices

Prefer the Rust standard library wherever practical.

Initially approved dependencies:

| Crate | Purpose |
|---|---|
| `serde` | Serialization framework |
| `serde_json` | JSON serialization |
| `thiserror` | Error handling |

The MQTT client library remains undecided.

Before introducing it, we will examine:

- API design.
- MQTT QoS support.
- Reconnection behaviour.
- Persistence and delivery integration.
- Runtime requirements.
- Maintenance and ecosystem maturity.

We will not introduce `sysinfo` for initial Linux collection because directly working with `/proc` and `/sys` is an important learning objective.

No dependency should be added without discussion and approval.

## 8. Sampling, Delivery and Reliability

The telemetry pipeline should support:

1. Periodic sampling.
2. Timestamp generation.
3. Message ID generation.
4. Sequence number management.
5. JSON serialization.
6. Bounded in-memory buffering.
7. Persistent local buffering.
8. MQTT publishing.
9. Reconnection and retry.
10. Delivery tracking.

The system should continue collecting telemetry when the MQTT broker is unavailable, subject to the defined storage limits.

### Delivery semantics

The initial delivery strategy will use MQTT QoS 1.

QoS 1 provides at-least-once delivery. Duplicate messages are possible.

Therefore:

- Messages must have unique identifiers.
- The receiver must support deduplication.
- Sequence numbers should help identify gaps and ordering.
- Broker acknowledgement and receiver-side processing must be treated as different events.

We must not claim exactly-once delivery merely because QoS 1 is enabled.

### Resource limits

Every queue and persistent buffer must have an explicit capacity.

The behaviour when capacity is reached must be documented and tested.

Retry policies must use bounded backoff and jitter.

## 9. Features Deliberately Deferred

The following are outside the initial implementation scope:

- Linux kernel modules.
- Device drivers.
- Rust FFI and C helpers.
- GPU telemetry.
- MQTT fleet management.
- Cloud infrastructure.
- Kubernetes deployment.
- Dashboards and visualization platforms.
- Advanced networking collectors.
- Advanced device and ECU integrations.

These can be considered as future extensions when the initial agent is stable.

## 10. Testing and Engineering Quality

Testing will be organized around the four architectural layers.

### Unit tests

| Layer | Testing focus |
|---|---|
| L1 — Linux | `/proc` and `/sys` parsers, malformed input, missing files |
| L2 — Collectors | CPU calculations, memory calculations, process handling |
| L3 — Model | Data structures, optional values, serialization contract |
| L4 — Output | JSON formatting, delivery policies and buffering components |

Parser tests should use controlled fixture data rather than depending on live machine values.

### End-to-end integration test

At least one integration test should exercise the complete telemetry pipeline:

1. Read actual Linux system information.
2. Pass readings through the collectors.
3. Construct the telemetry model.
4. Serialize the message.
5. Validate the output structure and essential fields.

Broker-dependent delivery tests should be separate tests with an explicit Mosquitto prerequisite.

### Failure experiments

The project should test:

- MQTT broker stopped.
- Network disconnected.
- Agent restarted while messages are buffered.
- Agent killed with pending messages.
- Duplicate MQTT delivery.
- Slow receiver.
- Persistent buffer full.
- Process disappearing during collection.
- Inaccessible Linux interface or sysfs attribute.

Record expected behaviour, actual behaviour and limitations.

### Performance measurements

Measure:

- CPU consumption of the agent.
- Memory consumption.
- Sampling duration.
- Message delivery latency.
- Behaviour under increasing process counts.

Performance claims must be based on actual measurements.

## 11. Implementation Milestones

The initial execution plan is:

| Date | Milestone | Expected outcome |
|---|---|---|
| Dec 26 | Repository and system collector | Linux system metrics collected and tested |
| Dec 27 | Process collector | Process inventory with robust error handling |
| Dec 28 | Message schema and MQTT publishing | Valid telemetry received through Mosquitto |
| Dec 29 | Persistent buffer and retry | Messages survive agent restart during broker outage |
| Dec 30 | Receiver deduplication and failure testing | Delivery and duplicate-handling behaviour validated |
| Dec 31 | Documentation and README | Architecture, guarantees, limitations and experiments documented |

Network and device collectors are subsequent extensions.

The dates are execution targets, not reasons to compromise correctness or understanding.

---

## Engineering Ownership Principles

The developer owns both the design and implementation.

Every significant engineering decision must be understood and defensible.

We will follow this workflow:

1. **Problem:** Identify the engineering problem.
2. **Design:** Examine possible approaches.
3. **Decision:** Explain the chosen approach and trade-offs.
4. **Approval:** Confirm the design before implementing significant changes.
5. **Implementation:** Build in small, understandable increments.
6. **Testing and review:** Understand what the tests establish, what they do not establish, and how the implementation behaves under failure.

For small, already-approved tasks, use one-step-at-a-time
guidance:

- State the command or change.
- Explain what it does, covering every command or line of code in the step. This is mandatory, however small the step. Explain each option, flag and symbol (such as `-p` or `>`) separately.
- Show the expected result.
- Wait for the developer's feedback before proceeding.

Never provide large blocks of implementation code without
first ensuring the developer understands the design.

Additional principles:

- No unnecessary abstractions.
- No `unsafe` without explicit discussion and justification.
- No asynchronous runtime or threads without a concrete requirement.
- No unbounded queues or buffers.
- No silent failure handling.
- No blindly accepting generated code.
- Every important implementation choice must be explainable by the developer.

**The objective is to build engineering judgement alongside the software.**