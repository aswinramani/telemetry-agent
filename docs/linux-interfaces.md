# Linux interfaces

## 1. Purpose

This document records the Linux interfaces used by the agent and the rules for accessing them. It focuses on the initial Linux ARM64 development environment.

Linux exposes much system information through virtual filesystems. Files under `/proc` and `/sys` are kernel-provided interfaces; they are not ordinary persistent files.

## 2. Initial system collector interfaces

| Information | Interface | Notes |
|---|---|---|
| CPU cumulative time counters | `/proc/stat` | CPU utilisation requires at least two readings and a delta calculation in L2. |
| Memory statistics | `/proc/meminfo` | Values are reported in documented units; parse units explicitly. |
| Uptime | `/proc/uptime` | The first value is uptime in seconds. |
| Load averages | `/proc/loadavg` | Contains 1-, 5- and 15-minute load averages, plus additional scheduler information. |

## 3. Process collector interfaces

| Information | Interface | Notes |
|---|---|---|
| Process list | `/proc` entries named by PID | The set of processes can change during enumeration. |
| Process metadata | `/proc/<pid>/stat` | Fields require careful parsing; the command name is parenthesized and may contain spaces or parentheses. |
| Process status and memory | `/proc/<pid>/status` | Human-readable key/value fields; some values may be unavailable due to permissions or process exit. |

The collector must tolerate a process disappearing between directory enumeration and file reading. PID reuse is a separate race to consider when correlating observations. Permission restrictions should be represented as per-process collection errors rather than causing the entire scan to fail.

## 4. Later network and device interfaces

These are documented for future work only; they are not part of the initial implementation scope.

| Information | Interface | Notes |
|---|---|---|
| Network interface counters and state | `/sys/class/net/<interface>/` | Includes statistics such as RX/TX bytes and packets. |
| Device attributes | Selected paths under `/sys/class/` and `/sys/devices/` | Available attributes depend on hardware, kernel configuration and drivers. |

Do not assume that a particular sysfs attribute exists on every machine. Treat optional hardware attributes as optional.

## 5. Access and parsing rules

1. Keep file reading separate from parsing.
2. Implement parsers as pure functions accepting `&str` where practical.
3. Include the path and operation in I/O errors.
4. Validate field counts, numeric conversions and units.
5. Do not silently convert malformed or missing data into zero.
6. Handle files changing or disappearing between reads.
7. Avoid assuming that process IDs, interface names or device entries remain stable during a sampling cycle.
8. Do not use `unwrap()` or `expect()` in normal collection paths.
9. Use fixtures for parser tests so tests do not depend on the developer machine's current telemetry.

## 6. Sampling and derived values

Some kernel counters are cumulative rather than instantaneous.

For CPU utilisation, L1 provides parsed counter readings. L2 compares two readings and derives a percentage from the counter deltas. The first reading establishes a baseline and should not be represented as a measured zero.

The same principle applies to future network throughput calculations: collect cumulative byte counters and derive rates from differences over elapsed time.

## 7. Platform assumptions

The development target is Ubuntu 26.04.1 LTS ARM64 (`aarch64`) running in UTM, as recorded in `AGENTS.md`. The implementation should use Linux interfaces rather than assume a particular physical device is present. Virtual machines may expose limited or synthetic hardware information.
