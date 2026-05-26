---
ID: DOC-ARCH-004
Revision: 1.0
Status: Approuvé
Author: Rémi Boivin
Approved by: Rémi Boivin (Architect)
Last modified: 2026-05-26
---

# Runtime Model

This document describes the Shield Core runtime model: threading, timing,
queues, inter-module communication, and execution guarantees.

## Execution Architecture

```mermaid
graph TB
    subgraph MainLoop["Main Loop (Orchestrator)"]
        ML_M[Mission Loop]
        ML_S[Safety Monitor]
        ML_D[Diagnostics Collector]
    end
    EB[Event Bus — asynchrone]
    subgraph Workers["Workers"]
        W_R[Recovery Worker]
        W_P[Policy Engine]
        W_M[Metrics Exporter]
    end

    MainLoop --> EB
    EB --> Workers
```

## Loops and Threads

### Main Loop (Orchestrator)
- Single thread, real-time priority
- Executes: mission update, safety evaluation, diagnostics collection
- Never blocks on I/O or network operations

### Event Bus
- Asynchronous communication between modules
- Single queue, reception order preserved
- Monitoring: if an event exceeds the processing threshold, it is logged and the emitting module is flagged

### Recovery Worker
- Separate thread, normal priority
- Triggered only when a failure is detected
- Recovery has a limited duration: if exceeded, emergency landing

### Metrics Exporter
- Separate thread, low priority
- Non-blocking: if the export fails, the thread waits and retries

## Timing Constraints

---

## Change History

| Rev | Date | Author | Description |
|-----|------|--------|-------------|
| 1.0 | 2026-05-26 | Rémi Boivin | Initial creation |

The values below are **ratios and relative constraints**, not absolute measurements.
They will be calibrated on the target hardware (Jetson / x86) once initial measurements are available.
Until locked down by CI measurement, they are marked **provisional**.

| Constraint | Ratio / Rule | Why |
|---|---|---|
| Main loop | ≤ 30% of available CPU time on worst-case hardware | Preserve capacity for bursts |
| Event processing | ≤ 10% of cycle time | An event must not slow down the loop |
| Failure detection | ≤ 3 cycles before the situation becomes irreversible | Fast detection without false positives |
| Full recovery | ≤ 25% of time before criticality (battery / mission) | Recovery must not be the bottleneck |
| Metrics export | ≤ 5% CPU time — low priority | Observability must never impact control |

## Queues

All inter-thread communication goes through blocking queues.

| Queue | Producer | Consumer | Max size | Saturation policy |
|---|---|---|---|---|
| `command_queue` | Application | Control adapter | 100 | Drop oldest |
| `telemetry_queue` | ROS adapter | Diagnostics | 1000 | Drop newest |
| `event_queue` | All | Event Bus | 500 | Block (back pressure) |
| `metric_queue` | All | Metrics Exporter | 5000 | Drop oldest |
| `recovery_queue` | Detector | Recovery Worker | 10 | Block (single queue) |

## Runtime Observability

Each thread exposes:
- **Frequency**: actual vs expected frequency
- **Latency**: measured cycle time
- **Overruns**: number of times max latency was exceeded
- **Queue depth**: current depth of each queue

These metrics are available via the Diagnostics port and exported
for the real-time dashboard.

## Global State Machine

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> ARMED: arm
    ARMED --> TAKEOFF: takeoff
    TAKEOFF --> NAVIGATING: alt reached
    NAVIGATING --> LANDING: objective complete
    LANDING --> COMPLETED: landed

    NAVIGATING --> FAILED: failure
    FAILED --> DETECTED
    DETECTED --> DIAGNOSING: diagnose
    DIAGNOSING --> RECOVERING: strategy chosen
    RECOVERING --> NAVIGATING: resume
    RECOVERING --> ESCALATED: recovery failed
    ESCALATED --> LANDING: emergency land
```

Every state transition is:
1. **Timestamped** with system timestamp and monotonic timestamp
2. **Logged** in the diagnostics context with the transition cause
3. **Traceable**: the full set of transitions in a session is replayable

## Known Limitations

### SPOF Event Bus
The Event Bus is the central nervous system: all inter-module communication
goes through it. **If it goes down, everything goes down.**

This choice is deliberate for this demonstration version:
- Simplicity takes precedence over resilience
- A redundant Event Bus adds complexity without demonstrable value for a demo
- The heartbeat and watchdog mechanism is designed to detect the failure,
  not to survive it

**Accepted consequence**: if the Event Bus fails, the system enters
emergency landing mode. Recovery after restart is not
automated. This is a known and documented limitation, not a bug.

### Saturated Queues
The saturation policies (Drop oldest, Drop newest) may lose
information. Under normal conditions, the max sizes are dimensioned
to avoid this. Under extreme stress conditions (telemetry burst),
data loss is accepted to preserve the critical loop.

### Uncalibrated Timing
The timing constraints above are **provisional ratios**,
not validated measurements. They will be adjusted after the first
measurement campaigns on target hardware. See the Timing Constraints
section for details.
