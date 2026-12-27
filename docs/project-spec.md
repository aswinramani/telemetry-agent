# Project Specification — Linux Device Diagnostics & Telemetry Agent

## 1. Project Objective

Build a Linux system and device diagnostics agent using Rust.

The agent will collect operating-system telemetry and reliably deliver it to an MQTT consumer, including during temporary network failures.

The project demonstrates practical engineering skills in:

- Rust systems programming.
- Linux userspace and kernel interfaces.
- Process and memory management.
- Networking and communication.
- Reliable message delivery.
- Distributed-systems failure handling.
- Performance measurement.

The project is intended to run on Linux ARM64 initially, using the Ubuntu ARM64 virtual machine.

## 2. Project Scope

### Initial scope

The initial implementation consists of:

1. Linux system telemetry collection.
2. Linux process telemetry collection.
3. Telemetry message construction.
4. JSON serialization.
5. MQTT publishing.
6. Persistent local buffering.
7. Reconnection and retry.
8. Receiver-side message validation and deduplication.
9. Automated tests and failure experiments.

### Deferred scope

The following are subsequent extensions:

- Network interface telemetry.
- Device and hardware telemetry.
- Automotive ECU integration.
- CAN communication.
- UART/SPI device integration.
- Kernel modules and device drivers.
- GPU telemetry.
- Cloud deployment and fleet management.

## 3. Functional Requirements

### FR-01: System telemetry

Collect:

- CPU utilisation.
- Total and available memory.
- Memory usage.
- System uptime.
- System load averages.

### FR-02: Process telemetry

Collect:

- Process ID.
- Parent process ID.
- Process name.
- Process state.
- Process memory information.

The collector must handle processes disappearing during enumeration.

### FR-03: Sampling

Support periodic telemetry collection using a configurable sampling interval.

### FR-04: Telemetry message construction

Each telemetry message must include:

- Device identifier.
- Unique message identifier.
- Timestamp.
- Sequence number.
- Schema version.
- Collected telemetry metrics.

### FR-05: Serialization

Serialize telemetry messages into JSON.

### FR-06: MQTT publishing

Publish telemetry messages to an MQTT broker using QoS 1 initially.

### FR-07: Offline operation

When the MQTT broker or network becomes unavailable:

- Continue telemetry collection.
- Persist messages locally.
- Attempt reconnection.
- Resume delivery after connectivity is restored.

### FR-08: Duplicate handling

The receiver must validate incoming messages and reject already-processed message identifiers.

### FR-09: Graceful shutdown

The agent should handle shutdown without unnecessarily losing messages that have already entered its managed delivery pipeline.

The precise durability guarantees depend on the approved persistence and acknowledgement design.

## 4. Non-Functional Requirements

### Reliability

- Partial collector failures should not automatically terminate the complete sampling cycle.
- MQTT delivery failures should be handled through bounded retry.
- Persistent messages should survive agent restarts according to the documented guarantees.
- Duplicate delivery must be handled at the receiver.

### Resource management

- Queues must be bounded.
- Persistent storage must have an explicit capacity.
- Retry delays must have an upper bound.
- Memory and CPU overhead must be measured.

### Maintainability

- Follow the four-layer architecture defined in `architecture.md`.
- Keep Linux-specific access separate from telemetry calculations.
- Keep telemetry contracts independent of the source and transport.
- Maintain automated unit and integration tests.

### Portability

- Initial target: Linux ARM64.
- Avoid unnecessary hardware-specific assumptions.
- Design Linux interface access so it can be tested independently.

## 5. Telemetry Message Contract

The initial message format is:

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

The exact schema and corresponding Rust structures will be finalized during implementation.

Sequence numbers should be maintained across restarts using persistent state.

## 6. Delivery Guarantees

The initial delivery mechanism uses MQTT QoS 1.

The application must account for the fact that QoS 1 provides at-least-once delivery and can produce duplicate messages.

The design should distinguish:

- Message creation.
- Local persistence.
- MQTT publishing.
- Broker acknowledgement.
- Receiver processing.
- Receiver-side deduplication.

The project must document which of these events are guaranteed and under what failure conditions.

Exactly-once application processing must not be claimed without a separately justified mechanism.

## 7. Failure Scenarios

The following scenarios must be tested:

| Scenario | Expected behaviour |
|---|---|
| MQTT broker stopped | Agent continues collecting and buffers messages |
| Network disconnected | Delivery pauses and reconnection is attempted |
| Agent restarted | Persisted messages are recovered |
| Agent killed with buffered messages | Previously persisted messages remain recoverable |
| Duplicate MQTT delivery | Receiver rejects already-processed message IDs |
| Slow receiver | Queue and buffer limits remain respected |
| Buffer capacity reached | Defined full-buffer policy is applied |
| Process disappears during collection | Other process and system collection continues |
| Linux interface inaccessible | Contextual collection error is recorded |

Each experiment should record expected behaviour, observed behaviour and any limitations.

## 8. Implementation Milestones

| Date | Milestone | Acceptance criteria |
|---|---|---|
| Dec 26, 2026 | Repository and system collector | System parsers pass fixture tests and actual VM values can be collected |
| Dec 27, 2026 | Process collector | Process information is collected and process exit races are handled |
| Dec 28, 2026 | Message schema and MQTT publishing | Valid JSON telemetry reaches a local Mosquitto subscriber |
| Dec 29, 2026 | Persistent buffer and retry | Messages survive an agent restart while the broker is unavailable |
| Dec 30, 2026 | Receiver deduplication and broker failure testing | Duplicate handling and delivery behaviour are demonstrated |
| Dec 31, 2026 | README and project documentation | Architecture, guarantees, limitations and test results are documented |

Network and device collectors are deferred until the initial milestones are complete.

Dates are execution targets. Correctness, understanding and documented behaviour take priority over meeting a date.

## 9. Testing Requirements

### Unit tests

Tests must cover:

- Linux interface parsing.
- Malformed input.
- Missing files and permission failures.
- CPU and memory calculations.
- Process collection edge cases.
- Model and message serialization.
- Output and delivery behaviour.

### End-to-end integration test

At least one integration test must exercise:

1. Linux data collection.
2. Collector processing.
3. Telemetry model construction.
4. JSON serialization.
5. Validation of the resulting message.

MQTT broker-dependent integration tests should be maintained separately.

### Failure testing

Execute the scenarios described in Section 7 and record the results.

## 10. Performance Validation

Measure actual:

- CPU usage.
- Memory consumption.
- Sampling duration.
- Message delivery latency.
- Buffer behaviour under load.

Do not report estimated or invented performance results as measurements.

## 11. Completion Criteria

The initial project is considered complete when:

- System telemetry collection works on Linux ARM64.
- Process telemetry collection works reliably.
- The telemetry message contract is implemented and tested.
- JSON serialization works.
- MQTT publishing works.
- Persistent buffering and retry work according to documented guarantees.
- The receiver performs message validation and deduplication.
- Unit and integration tests pass.
- Required failure experiments are documented.
- Performance measurements are recorded.
- The README explains architecture, usage, guarantees and limitations.
- The developer can explain and defend the implementation and architectural decisions.
  
---

**Related documents:**

- `architecture.md` — Internal architecture and layer responsibilities.
- `technical-design-discussions.md` — Technical decisions and engineering principles.
