# telemetry-agent

A Linux device diagnostics and telemetry agent written in Rust. It is designed to collect operating-system telemetry and deliver it to an MQTT (Message Queuing Telemetry Transport) consumer, including through temporary network failures.

> **Status:** design stage. No code has been written yet, so the features below are planned, not working.

## Planned features

- System telemetry: CPU utilisation, memory, uptime and load averages.
- Process telemetry: process ID, parent ID, name, state and memory.
- One-shot or periodic sampling with a configurable interval.
- Versioned JSON messages published with MQTT QoS (Quality of Service) 1.
- Bounded on-disk buffering, with reconnection and retry when the broker is unavailable.
- A separate receiver that validates and deduplicates messages.

## Architecture

```text
Linux (/proc, /sys)
  -> L1 Linux interfaces
  -> L2 Collectors
  -> L3 Model
  -> L4 Output
  -> MQTT broker
  -> Receiver (separate application)
```

A thin orchestrator coordinates the layers. See [docs/architecture.md](docs/architecture.md).

## Delivery guarantees

QoS 1 is at-least-once, so duplicates are possible and the receiver must remove them. Exactly-once delivery is not claimed. The precise guarantees and limitations will be documented once the persistence design is approved.

## Target platform

Linux ARM64, initially an Ubuntu 26.04 virtual machine.

## Documentation

- [Project specification](docs/project-spec.md): scope, requirements, failure scenarios and milestones.
- [Architecture](docs/architecture.md): layers, modules and dependency direction.
- [Technical design](docs/tech-design.md): technology choices and engineering principles.
- [AGENTS.md](AGENTS.md): working rules for coding assistants.
