---
ID: DOC-VIS-004
Revision: 1.0
Status: Approved
Author: Rémi Boivin
Approved by: Rémi Boivin (Architect)
Last modified: 2026-05-26
---

# Reliability Principles

## Guarantees

### Safety

| Guarantee | Detail |
|-----------|--------|
| Final veto | Safety can block any command before execution. No other context can override this veto. |
| Bounded timeout | Safety evaluation never blocks the main loop. Max timeout guaranteed by watchdog. |
| Traceability | Every safety violation is logged with timestamp, context, and decision. |

### Mission

| Guarantee | Detail |
|-----------|--------|
| Validated transitions | Every state transition checks guards and invariants before execution. Forbidden transitions are blocked at initiation. |
| Full traceability | Each transition is timestamped (system time + monotonic), logged with its cause, and replayable. |
| Planned recovery | From FAILED → DETECTED → DIAGNOSING → RECOVERING → NAVIGATING, each step has success/failure criteria. |

### Diagnostics

| Guarantee | Detail |
|-----------|--------|
| Read-only | Diagnostics observes without ever commanding. It cannot modify the system state. |
| Persistence | The diagnostic state survives a recovery. Alerts and metrics are not reset by a recovery. |
| Explicit severity | Every alert is classified: DEBUG, INFO, WARN, ERROR, CRITICAL. |

## Invariants

1. **The domain never depends on anything** — no ROS, PX4, middleware, or adapter imports
2. **All inter-module communication goes through explicit ports** — no direct calls between domain modules
3. **Adapters are interchangeable** — simulation ≡ real via interface contract
4. **System state is always observable** — no black boxes, no hidden state
5. **Every state transition is traced** — replayability is a first-class requirement
6. **Safety overrides Policy** — a safety rule cannot be disabled by a policy rule
7. **Queues have documented limits** — saturation is expected behavior, not a bug

## Known limitations

| Limitation | Impact | Decision |
|------------|--------|----------|
| SPOF Event Bus | If the Event Bus goes down, everything goes down → emergency landing | Accepted: simplicity > resilience for the demo scope |
| Saturated queues | Data loss under extreme stress conditions | Accepted: sufficient sizing for nominal load |
| Uncalibrated timing | Timing constraints are provisional ratios | Accepted: calibration on target hardware after initial measurements |
| Metrics Collector coupled to Prometheus | Cannot change backend without modifying the domain | Accepted: documented exception, reassess if a second backend is added |

## Waiver conditions

Any waiver of these principles requires:
1. An ADR documenting the justification
2. A reassessment clause (condition that will trigger the removal of the waiver)
3. An explicit mention in the relevant architectural document
