# Architecture

## 1. Overview

The Linux Device Diagnostics & Telemetry Agent is a Rust application designed to collect operating-system and device telemetry and reliably deliver it to an MQTT consumer.

The application follows a four-layer architecture:

| Layer | Name | Primary responsibility |
|---|---|---|
| L1 | Linux | Linux interfaces and platform-specific access |
| L2 | Collectors | Telemetry collection, interpretation and calculations |
| L3 | Model | Data structures and telemetry contracts |
| L4 | Output | Serialization and reliable message delivery |

A thin application orchestrator coordinates the layers.

The architecture should support future telemetry sources and output mechanisms without tightly coupling the core data model to a particular operating system interface or transport.

## 2. High-Level Architecture

```text
                  Linux Operating System
                           |
                           v
                 L1 — Linux Interface
                 /proc, /sys, processes
                           |
                           v
                   L2 — Collectors
              System / Process / Network
                           |
                           v
                     L3 — Model
             Telemetry structures and contracts
                           |
                           v
                     L4 — Output
              Serialization and Delivery
                           |
                           v
                    MQTT Broker
                           |
                           v
                  External Receiver
```

The application orchestrator coordinates sampling, telemetry construction and delivery.

The receiver is a separate application and is not part of the agent's four internal layers.

## 3. Layer Responsibilities

### L1 — Linux

**Purpose:** Provide access to Linux operating-system interfaces and convert their raw representations into structured readings.

Responsibilities:

- Read information exposed through `/proc`.
- Read hardware and device information exposed through `/sys`.
- Access process-specific information.
- Parse Linux interface data.
- Handle filesystem access failures and malformed input.
- Provide reusable low-level Linux interface functionality.

Examples:

- Reading `/proc/stat`.
- Reading `/proc/meminfo`.
- Reading `/proc/uptime`.
- Reading `/proc/loadavg`.
- Enumerating `/proc/[pid]` entries.

Design principles:

- Keep filesystem access separate from parsing wherever practical.
- Prefer pure parsing functions accepting `&str`.
- Include file paths and operation context in errors.
- Do not assume that processes or device entries remain available between reads.
- Do not silently substitute missing information with zero.

L1 must not contain telemetry calculations, message serialization or MQTT-specific logic.

### L2 — Collectors

**Purpose:** Convert low-level Linux readings into meaningful telemetry.

Responsibilities:

- Collect data using L1.
- Interpret raw readings.
- Perform calculations and derive metrics.
- Handle source-specific collection behaviour.
- Construct telemetry values using L3 model structures.
- Support partial collection failures.

Examples:

**System collector**
- CPU utilisation.
- Memory usage.
- System uptime.
- Load averages.

**Process collector**
- PID and PPID.
- Process name and state.
- Process memory information.
- Process inventory.

Future collectors may include:

- Network interface telemetry.
- Device and hardware telemetry.

Calculations such as CPU utilisation and network throughput belong here because they depend on comparing successive measurements.

L2 must not handle terminal presentation, JSON formatting or MQTT publishing.

### L3 — Model

**Purpose:** Define the application's telemetry data contracts.

L3 is a data-model layer only. It must not become a general-purpose application-logic layer.

Responsibilities:

- Define telemetry structures.
- Define data types and units.
- Represent optional measurements.
- Define message metadata.
- Define schema versioning.
- Provide consistent data contracts between collectors and output components.

Potential structures:

- `CpuTelemetry`
- `MemoryTelemetry`
- `ProcessTelemetry`
- `NetworkTelemetry`
- `SystemTelemetry`
- `TelemetryMessage`

The model should be independent of Linux filesystem paths, collector implementation details and MQTT client libraries.

Future telemetry sources should be able to produce compatible model structures without requiring the model to understand the underlying source.

### L4 — Output

**Purpose:** Serialize and deliver telemetry to external consumers.

Responsibilities:

- Serialize telemetry models into JSON.
- Support machine-readable output.
- Publish telemetry through MQTT.
- Manage bounded message queues.
- Persist messages when delivery is unavailable.
- Retry failed deliveries.
- Reconnect to the MQTT broker.
- Track message delivery and acknowledgements.
- Support graceful shutdown.

The delivery implementation must respect the reliability guarantees defined in the project specification.

L4 must consume L3 models rather than accessing Linux interfaces directly.

## 4. Application Orchestration

The application orchestrator coordinates the four layers.

Its responsibilities include:

- Starting the collection cycle.
- Invoking the relevant collectors.
- Combining collected telemetry into the message model.
- Passing messages to the output layer.
- Managing application lifecycle and shutdown.

It should remain thin and should not absorb the responsibilities of the individual layers.

## 5. Module Organization

The initial implementation will use a single Rust package.

Proposed source structure:

```text
src/
├── main.rs
├── cli.rs
├── agent.rs
│
├── l1_linux/
│   ├── mod.rs
│   ├── procfs/
│   │   ├── mod.rs
│   │   ├── cpu.rs
│   │   ├── memory.rs
│   │   └── process.rs
│   └── sysfs/
│       ├── mod.rs
│       ├── network.rs
│       └── device.rs
│
├── l2_collectors/
│   ├── mod.rs
│   ├── system.rs
│   ├── process.rs
│   ├── network.rs
│   └── device.rs
│
├── l3_model/
│   ├── mod.rs
│   ├── telemetry.rs
│   ├── cpu.rs
│   ├── memory.rs
│   ├── process.rs
│   └── network.rs
│
└── l4_output/
    ├── mod.rs
    ├── json.rs
    └── mqtt.rs
```

This is the proposed logical organization. Files should be introduced incrementally as functionality is implemented rather than creating empty modules in advance.

## 6. Dependency Direction

The architecture should maintain clear dependency boundaries.

```text
L1 — Linux
   ^
   |
L2 — Collectors
   |
   v
L3 — Model
   ^
   |
L4 — Output
```

More precisely:

- L2 uses L1 to obtain source readings.
- L2 produces L3 telemetry structures.
- L4 consumes L3 structures.
- The orchestrator coordinates L2 and L4.
- L1 must not depend on L2, L3 or L4.
- L3 must not depend on Linux interfaces or MQTT implementation details.

The model is the shared data contract, not a dependency on platform-specific behaviour.

## 7. Future Extensibility

The architecture should allow additional telemetry sources.

Potential future sources include:

- Linux `/proc` and `/sys`.
- CAN-connected automotive ECUs.
- UART- or SPI-connected embedded devices.
- IoT devices communicating through MQTT.
- Other hardware-specific interfaces.

A new source may require:

1. A source-specific L1 interface implementation.
2. An L2 collector to interpret and normalize the source data.
3. New or extended L3 model structures where necessary.
4. L4 serialization changes if the message contract changes.

The existing telemetry sources and output mechanisms should remain unaffected wherever possible.

The model may eventually become an independent Rust crate if multiple applications or collectors require it. This extraction is deferred until there is a demonstrated need.

## 8. Testing Architecture

Testing will follow the four architectural layers.

### 8.1. Unit Tests

Unit tests will be organized by architectural layer.
Unit tests will be maintained under the `tests/unit/` directory.

```text
tests/
├── unit/
      ├── l1_linux/
      │   ├── mod.rs
      │   └── ...
      ├── l2_collectors/
      │   ├── mod.rs
      │   └── ...
      ├── l3_model/
      │   ├── mod.rs
      │   └── ...
      └── l4_output/
      ├── mod.rs
      └── ...
```

Unit tests will reside inside tests/unit/<level> path using Rust's `#[cfg(test)]` convention.

Testing responsibilities:

| Layer | Testing focus |
|---|---|
| L1 — Linux | `/proc` and `/sys` parsers, malformed input, missing files and errors |
| L2 — Collectors | CPU calculations, memory calculations and process handling |
| L3 — Model | Data structures, optional values and serialization contracts |
| L4 — Output | JSON formatting, buffering and delivery components |

### 8.2. Integration Tests

Integration tests will be maintained under the `tests/integration/` directory.

```text
tests/
└── integration/
    └── telemetry_pipeline.rs
```

The integration test will exercise the complete telemetry pipeline:

1. Read actual Linux system information.
2. Pass readings through the collectors.
3. Construct the telemetry model.
4. Serialize the telemetry message.
5. Validate the resulting message structure and essential fields.

The integration test must verify the interaction between architectural layers rather than testing individual functions in isolation.

### 8.3. Testing Principles

- Use fixture data for parser tests.
- Avoid depending on exact live CPU, memory or process values.
- Test error handling and partial collection failures.
- Validate structural correctness and reasonable invariants.
- Keep MQTT broker-dependent tests separate from tests that do not require an external service.
- Follow Rust's conventional distinction between unit tests and integration tests.

## 9. Architectural Constraints

The implementation should follow these principles:

- Start with one Rust package.
- Maintain explicit layer responsibilities.
- Prefer simple synchronous execution initially.
- Avoid unnecessary abstractions.
- Avoid `unsafe` unless explicitly discussed and justified.
- Keep queues and buffers bounded.
- Support partial collection failures.
- Keep the model independent of source and transport details.
- Introduce dependencies only after reviewing their trade-offs.

## 10. Related Documentation

- `project-spec.md` — Project objectives, scope, milestones and acceptance criteria.
- `technical-design-discussions.md` — Technical design decisions, dependencies, message contract, testing and engineering principles.
