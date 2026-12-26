# Architecture

## 1. Purpose

The Linux Device Diagnostics & Telemetry Agent collects operating-system telemetry and delivers it to an MQTT consumer, including during temporary network failures.

The internal design uses four logical layers:

1. **L1 — Linux:** platform-facing access to Linux interfaces and parsing of their raw representations.
2. **L2 — Collectors:** interpretation and calculation of telemetry from source readings.
3. **L3 — Model:** the data contract; typed structures and shared representations of telemetry.
4. **L4 — Output and delivery:** serialization and delivery of telemetry, including MQTT publishing and offline delivery behaviour.

The receiver is a separate consumer outside these four internal layers. An application orchestrator coordinates the layers but is not an additional data-processing layer.

## 2. Layer responsibilities

### L1 — Linux

Responsibilities:

- Read Linux-provided information from `/proc` and `/sys`.
- Keep filesystem access separate from parsing where practical.
- Parse raw text through pure functions that accept `&str`.
- Return contextual errors for failed reads and malformed data.
- Tolerate processes disappearing and optional attributes being unavailable.

L1 should not calculate application-level telemetry such as CPU utilisation, construct output JSON, or know about MQTT.

### L2 — Collectors

Responsibilities:

- Convert L1 readings into useful telemetry.
- Perform calculations that require multiple readings, such as CPU utilisation.
- Apply domain-specific interpretation and validation.
- Build values represented by L3 model types.
- Handle partial collection failures without unnecessarily failing the whole sampling cycle.

Examples:

- CPU collector calculates utilisation from differences between cumulative CPU counters.
- Memory collector derives used memory from total and available memory.
- Process collector builds a process inventory while tolerating process exit races.
- Future network collector calculates rates from interface counters.

L2 should not perform terminal formatting or MQTT delivery.

### L3 — Model

L3 is a contract and data-model layer, not an application-logic layer.

Responsibilities:

- Define typed telemetry structures.
- Define field names, types, units, optionality and schema version.
- Define the message envelope and the representation of collection errors where required.
- Keep models independent of Linux file paths, MQTT client details and output formatting.

Examples include `CpuTelemetry`, `MemoryTelemetry`, `ProcessTelemetry`, and the top-level telemetry message.

Calculations and source-specific parsing do not belong in L3.

### L4 — Output and delivery

Responsibilities:

- Serialize model values, initially as JSON.
- Publish messages to MQTT.
- Apply the agreed bounded queue, persistent buffering, retry, reconnect and delivery-tracking policies.
- Handle graceful shutdown and preserve messages according to the documented delivery guarantees.

The MQTT client choice remains undecided until its options and trade-offs have been reviewed and approved.

L4 consumes L3 contracts. It should not read `/proc` or `/sys` directly.

## 3. Data flow

```text
Linux interfaces
      |
      v
L1 — Linux access and parsing
      |
      v
L2 — Collectors and calculations
      |
      v
L3 — Typed telemetry model / message contract
      |
      v
L4 — Serialization and delivery
      |
      v
MQTT broker
      |
      v
External receiver
```

The application orchestrator coordinates sampling and delivery. It should remain thin and should not absorb the responsibilities of the four layers.

## 4. Source independence and future extension

The model describes telemetry, not the mechanism used to obtain it. This allows future source-specific collectors to produce model values without making the model depend on those sources.

Potential future sources include Linux interfaces, CAN-connected automotive electronic control units (ECUs), UART/SPI-connected devices and IoT messages. These are architectural examples only; they are not part of the current implementation scope unless explicitly approved.

An Electronic Control Unit (ECU) is an embedded controller in a vehicle. CAN is one possible communication network used by vehicle ECUs; an ECU and a communication protocol are not the same thing.

Adding a new telemetry type may require:

- A new L3 model type or a compatible schema extension.
- A source-specific L1 adapter, if a new platform interface is involved.
- An L2 collector to interpret and normalize the source data.
- Output/schema changes if the serialized contract changes.

Existing collectors and outputs should remain unchanged where their contracts do not need to change.

## 5. Crate and module boundaries

The initial implementation remains one Rust package. The four layers are logical module boundaries, not four separate crates.

L3 may become an independent crate later if it is reused by multiple applications or collectors and its API has stabilized. We should extract it only when there is a demonstrated reuse or dependency-management benefit.

## 6. Current implementation scope

Follow the scope and milestone order in [`project-spec.md`](project-spec.md) and `AGENTS.md`.

For the initial December 2026 increment:

- Implement the system collector.
- Implement the process collector.
- Define the message schema and MQTT publishing.
- Add persistent buffering and retry.
- Add receiver-side deduplication and the broker-outage experiment.
- Document the README.

Network and device collectors are later work. Do not implement them as part of the initial increment unless the developer explicitly changes the scope.

## 7. Testing strategy

Tests are organized by behaviour and layer:

- **L1 unit tests:** pure parsers using fixture strings; filesystem error handling where testable.
- **L2 unit tests:** calculations and collector behaviour, including boundary cases.
- **L3 unit tests:** model invariants and serialization contract.
- **L4 unit tests:** serialization/output and delivery-policy components that can be tested without a live broker.
- **End-to-end integration test:** exercise a complete sampling-to-message path and validate the resulting message structure. A broker-backed delivery test is a separate integration/failure test because it requires an external service.

Do not make tests depend on exact live CPU, memory or process values. Prefer structural assertions, invariants and controlled fixtures. Tests that require Linux or Mosquitto should state and document those prerequisites.

## 8. Quality attributes

The design should favour:

- Explicit ownership and understandable data flow.
- Small modules with clear responsibilities.
- Bounded queues and buffers.
- Contextual errors and partial success where appropriate.
- No `unsafe` unless explicitly approved and justified.
- No asynchronous runtime or threads unless a concrete requirement justifies them.
- Measured performance and resource use; never invent results.
