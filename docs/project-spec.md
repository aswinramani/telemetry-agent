# Linux Device Diagnostics & Telemetry Agent

## Objective

A Rust application that collects operating-system and device telemetry and reliably delivers it to an MQTT consumer, including during temporary network failures. It demonstrates Linux interfaces, processes and file descriptors, networking, and distributed-systems reliability.

It is done when the agent collects telemetry and delivers it to an MQTT consumer through outages, with tests, failure experiments and measurements to prove it.

## Milestones

| Date (2026) | Milestone | Done when |
|---|---|---|
| 26 Dec | Repository and system collector | Parsers pass fixture tests; real values print on the VM |
| 27 Dec | Process collector | A process exiting mid-scan does not fail the run |
| 28 Dec | Message schema and MQTT publish | `mosquitto_sub` shows valid JSON |
| 29 Dec | Persistent buffer and retry | Messages survive an agent restart with the broker stopped |
| 30 Dec | Receiver deduplication and broker-kill test | No missing sequence numbers; duplicates rejected |
| 31 Dec | README | Architecture, guarantees and limitations written |

Later: network and device collectors, remaining failure experiments, measurements.

## Architecture

```text
Linux: /proc, /sys, network interfaces, process info
        |
Rust agent: system, process, network and device collectors
        |
Telemetry engine: sampling, timestamps, message IDs, sequence numbers, JSON
        |
Delivery engine: bounded queue, persistent buffer, retry and reconnect, delivery tracking
        |
MQTT broker (local Mosquitto first)
        |
Receiver: validate, deduplicate by message ID, process
```

Keep modules independent and the design simple.

## Modules

1. **System collector:** CPU (`/proc/stat`), memory (`/proc/meminfo`), uptime (`/proc/uptime`), load (`/proc/loadavg`). CPU usage needs two samples, since the counters are cumulative.
2. **Process collector:** PID, PPID, name, memory, CPU where practical (`/proc/[pid]/stat`, `/proc/[pid]/status`). Handle disappearing processes, PID reuse and permission limits.
3. **Network collector:** interface name, state, rx/tx bytes and packets, errors (`/sys/class/net/`).
4. **Device collector:** selected attributes from `/sys/class/` and `/sys/devices/`. Handle missing or unreadable attributes.
5. **Telemetry engine:** periodic sampling, timestamps, message IDs, sequence numbers, JSON, bounded in-memory queue.
6. **Delivery engine:** MQTT publish at QoS 1, reconnect with bounded backoff and jitter, persistent local buffer, delivery tracking, graceful shutdown.
7. **Receiver:** small consumer that validates messages and rejects duplicate message IDs.

## Message format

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

Persist the sequence counter across restarts so a crash does not reset it. Bound the receiver's dedup window so it does not grow forever.

## Offline behaviour

1. Keep collecting.
2. Persist messages locally.
3. Detect connection failure.
4. Reconnect with bounded backoff and jitter.
5. Publish buffered messages.
6. Track acknowledgements.
7. Deduplicate at the receiver.

QoS 1 allows duplicates. Distinguish transport delivery, broker acknowledgement, application processing and application-level deduplication.

## Failure experiments

Disconnect the network, stop the broker, restart the agent, kill the agent while messages are buffered, slow the receiver, deliver duplicates, fill the local buffer, make a process disappear mid-collection, read an inaccessible sysfs attribute. For each: record the expected behaviour, the actual result, what is guaranteed and what is not.

## Quality gates

Runs on Linux. Unit and integration tests. Documented architecture and decisions. Failure-injection results. Measured CPU, memory and delivery numbers (never invented). The developer can explain and defend all of it.
