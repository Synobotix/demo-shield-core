---
ID: DOC-SPEC-002
Revision: 1.0
Status: Draft
Author: Rémi Boivin
Approved by: (pending architectural review)
Last modified: 2026-05-26
---

# Failure Detection — NLSpec

Status: Draft
Owner: Platform
Last Updated: 2026-05-25
Related ADRs: ADR-003 (Event Bus SPOF — watchdog_fired events transitent par l'Event Bus; une panne du bus rend la détection de défaillance aveugle)

---

## 1. Overview

### 1.1 Purpose
This spec describes how Shield Core **detects runtime failures**.
It defines the failure sources, detection mechanisms, watchdog configuration,
and confirmation logic that decides when a system anomaly becomes a confirmed
failure that triggers a state machine transition.

It does NOT cover:
- What happens after detection (see Recovery NLSpec)
- Safety veto logic (see Safety Monitor NLSpec)
- Health indicator computation (see Diagnostics Engine NLSpec)
- Mission state machine transitions (see Mission State Machine NLSpec)

### 1.2 Goals
- Detect any single-point failure within bounded time
- No false positives that cause unnecessary recovery
- Every detection is observable and traceable
- Failure confirmation requires consistency (no single sensor triggers recovery)

### 1.3 Non-Goals
- Predict failures before they happen (prognostics)
- Distinguish between sensor failure and environment change
- Hardware-level fault tolerance (ECC, redundancy at hardware layer)

---

## 2. Ownership

This spec spans two modules with a clear boundary:

| Module | Owns | Does NOT own |
|---|---|---|
| **Safety Monitor** | Watchdog timers, heartbeat monitoring, hardware-level timeouts | Pattern matching, confirmation logic, failure classification |
| **Failure Detection** | Confirmation levels (ANOMALY/DEGRADED/CONFIRMED), cross-source correlation, trigger decision | Timer management, watchdog lifecycle (ARMED/FIRED) |

**Data flow**: Safety Monitor emits `watchdog_fired(name)` events. Failure Detection
consumes these events, evaluates patterns against confirmation rules, and emits
`failure_confirmed(report)` when thresholds are met.

This separation allows independent testing: Safety = "does the timer fire at the right time?",
Failure Detection = "does the pattern of firings reach CONFIRMED correctly?".

---

## 3. Failure sources

Failures originate from one of four sources. Each source maps to a specific
detection mechanism.

| Source | Examples | Detection mechanism | Detection owner |
|---|---|---|---|
| Sensor degradation | IMU drift, camera loss, lidar timeout, GPS dropout | Health indicators (Diagnostics port) | Safety Monitor |
| Communication loss | ROS 2 topic timeout, PX4 MAVLink heartbeat lost, Event Bus queue full | Watchdog timer | Safety Monitor |
| Software fault | Domain logic timeout, action timeout, state machine invariant violation | Execution watchdog | Safety Monitor |
| External condition | Battery critical, geofence breach, operator emergency | Direct trigger | External (operator or hardware) |

---

## 4. Watchdog model

### 4.1 Watchdog lifecycle (owned by Safety Monitor)

```
UNREGISTERED → REGISTERED → ARMED → FIRED → CLEARED → ARMED
                              ARMED → CLEARED (normal reset)
                              FIRED → RESET (operator ack)
```

When a watchdog FIRES, Safety Monitor emits a `watchdog_fired(name)` event
to the Event Bus. Failure Detection consumes this event for confirmation logic.

### 4.2 Watchdog configuration

| Parameter | Type | Required | Default |
|---|---|---|---|
| `name` | string (unique) | Yes | — |
| `source` | enum (SENSOR, COMMS, SOFTWARE, EXTERNAL) | Yes | — |
| `timeout_ms` | integer > 0 | Yes | — |
| `auto_arm` | boolean | No | true |
| `failure_class` | enum (DEGRADED, CRITICAL, TERMINAL) | Yes | — |
| `cooldown_ms` | integer ≥ 0 | No | 0 |

### 4.3 Built-in watchdogs

These watchdogs are registered automatically at boot. They cannot be
overwritten or unregistered.

| Name | Source | Timeout | Failure class | Auto-arm |
|---|---|---|---|---|
| `wd_imu_stream` | SENSOR | 500 ms | CRITICAL | true |
| `wd_ros2_heartbeat` | COMMS | 1000 ms | CRITICAL | true |
| `wd_px4_heartbeat` | COMMS | 2000 ms | CRITICAL | true |
| `wd_action_timeout` | SOFTWARE | 2× expected duration | CRITICAL | true |
| `wd_battery_critical` | EXTERNAL | — (threshold, see Diagnostics spec) | TERMINAL | true |
| `wd_geofence` | EXTERNAL | — (threshold, see Diagnostics spec) | TERMINAL | true |

The following watchdogs are **not software-implemented** — they require
hardware support:
- **Main loop watchdog**: Requires external hardware watchdog (STM32, PMIC,
  or supervisor IC). If the main loop stops sending heartbeat pulses to
  the hardware watchdog within 3× the expected cycle time, the hardware
  watchdog triggers a system reset or emergency landing via a dedicated
  fail-safe circuit. This is outside the scope of this spec.
- **SLAM confidence watchdog**: Threshold-based, evaluated by Diagnostics
  Engine (see Diagnostics NLSpec for thresholds and behavior).

### 4.4 Adapter-registered watchdogs

Adapters may register additional watchdogs at initialization via:

```
register_watchdog(name: str, source: Source, timeout_ms: int, failure_class: FailureClass) -> Result
```

Rules:
- Names must be unique. If an adapter registers a name matching a built-in
  watchdog, the registration is rejected with `NameConflict`.
- Built-in watchdogs are never overwritten.
- Registration is only allowed during initialization (before system transitions
  to S1 IDLE). Registration after S1 is rejected.

---

## 5. Failure confirmation

A single watchdog firing does NOT immediately trigger S4 → S7 FAILED.
The system distinguishes between **transient anomalies** and **confirmed failures**.

### 5.1 Confirmation levels

| Level | Meaning | Consequence |
|---|---|---|
> **Req ID: FD-01** — Anomaly detection. Signal anormal détecté en < 3 cycles.

| ANOMALY | Single watchdog fired OR single health indicator below threshold | Logged, observable, no state change |
| DEGRADED | Same watchdog fired 2 of last 3 evaluation cycles OR 2+ watchdogs from same source fired | Alert emitted + runtime adaptation per watchdog (see 5.3) |
| CONFIRMED | Same watchdog fired 3 of last 5 cycles OR watchdogs from 2+ different sources fired | S4 → S7 FAILED transition triggered |

> **Req ID: FD-02** — Confirmation: ANOMALY → DEGRADED → CONFIRMED. Transition correcte via 3 états.

### 5.2 Confirmation rules

- [CFM-1] An ANOMALY never triggers a state machine transition.
- [CFM-2] A CONFIRMED failure always triggers S4 → S7 FAILED.
- [CFM-3] DEGRADED triggers per-watchdog adaptation (see 5.3) but does NOT
  change the state machine.
- [CFM-4] EXTERNAL source failures (battery, geofence) are CONFIRMED immediately —
  no confirmation delay.
> **Req ID: FD-03** — Faux positif rejeté. Signal normal → pas de CONFIRMED.

- [CFM-5] If a watchdog returns to normal (CLEARED) before reaching CONFIRMED,
  the anomaly counters are reset.
- [CFM-6] Once S7 FAILED is entered, the original trigger, confirmation history,
  and all related watchdog states are frozen into the failure report.

### 5.3 Per-watchdog DEGRADED adaptations

When a watchdog reaches DEGRADED level, the following adaptation is applied.
Each adaptation is reverted when the watchdog returns to CLEARED.

| Watchdog | DEGRADED adaptation | Revert on clear |
|---|---|---|
| `wd_imu_stream` | Reduce linear velocity to 50% max | Yes |
| `wd_ros2_heartbeat` | Initiate diagnostics deep-ping of ROS 2 nodes | Yes |
| `wd_px4_heartbeat` | Reduce angular velocity to 50% max | Yes |
| `wd_action_timeout` | Increase action retry count by 1 | No (sticky for mission) |
| `wd_battery_critical` | Immediate transition to FAILED (see CFM-4) | N/A |
| `wd_geofence` | Immediate transition to FAILED (see CFM-4) | N/A |

Adaptations are applied by the Failure Detection module emitting an
`adaptation(name, action)` event consumed by the Orchestrator.

---

## 6. Failure classification

Each confirmed failure carries a classification used by the Recovery Manager.

| Field | Values | Description |
|---|---|---|
| `source` | SENSOR, COMMS, SOFTWARE, EXTERNAL | Origin of the failure |
| `severity` | DEGRADED, CRITICAL, TERMINAL | Impact on mission |
| `watchdog_id` | string | Which watchdog triggered confirmation |
| `trigger_count` | integer | Number of watchdog fires before confirmation |
| `detection_latency_ms` | integer | Time from first anomaly to confirmation |
| `system_snapshot` | dict | Frozen health state at confirmation moment |

### Detection latency constraint

`detection_latency_ms` must not exceed 3× the longest timeout among all
watchdogs involved in the confirmation. This is a relative constraint —
it scales with the actual watchdog configuration.

Example: if the longest involved watchdog has a 1000ms timeout and confirmation
requires 3 of 5 cycles, expected latency ≤ 3000ms. This is a CI-verifiable bound.

---

## 7. Interface with State Machine

The Failure Detection system produces exactly one trigger consumed by the
Mission State Machine:

| Trigger | From | To | Payload |
|---|---|---|---|
> **Req ID: FD-04** — Événement FailureEmitted sur CONFIRMED. EventBus reçoit FailureEmitted.

| `failure_confirmed` | S7 FAILED | S8 DETECTED | FailureReport (see Section 6) |

The trigger `failure_confirmed` is emitted when:
1. Any watchdog reaches CONFIRMED level (Section 5)
2. The system is currently in S4 NAVIGATING

**Exceptions**: If the system is NOT in S4 NAVIGATING when a failure is confirmed:
- **COMMS** and **EXTERNAL** source failures still trigger `failure_confirmed`
  (a comms loss during TAKEOFF is a real problem, not spurious).
- **SENSOR** source failures are logged and marked `spurious` — no state machine
  transition occurs.
- The watchdog is cleared and re-armed after logging.

---

## 8. Guards

| ID | Guard | Evaluated by | When |
|---|---|---|---|
| G100 | `failure_confirmed == True AND (current_state == NAVIGATING OR source in [COMMS, EXTERNAL])` | Failure Detector | Before emitting trigger |

---

## 9. Failure injection

Every watchdog must be testable via failure injection. The system exposes:

```
inject_failure(watchdog_name: str) -> Result
```

This call simulates the condition that would cause the watchdog to fire.
It is only available when the system is in simulation mode or demo mode.

**Injection test requirements** (see DoD):
- Each built-in watchdog can be triggered via `inject_failure()`
- After injection, the confirmation progression (ANOMALY → DEGRADED → CONFIRMED)
  is observable via the event stream
- EXTERNAL watchdogs reach CONFIRMED immediately (single injection)
- Non-EXTERNAL watchdogs require repeated injection (matching the 3-of-5 rule)
- Spurious handling is testable: inject SENSOR failure outside NAVIGATING,
  verify no state change + log marked `spurious`

---

## 10. Observability

The Failure Detection system exposes:

- `active_watchdogs` — list of registered watchdogs with current state
- `fired_watchdogs` — watchdogs that have fired since last reset
- `anomaly_count` — total anomalies detected (all levels)
- `confirmed_failures` — total confirmed failures
- `spurious_events` — confirmed failures received outside NAVIGATING
- `detection_latency_p50` and `detection_latency_p99` — latency percentiles

---

## 11. Data contracts

### FailureReport

```json
{
  "source": "enum (SENSOR, COMMS, SOFTWARE, EXTERNAL)",
  "severity": "enum (DEGRADED, CRITICAL, TERMINAL)",
  "watchdog_id": "string",
  "trigger_count": "uint64",
  "detection_latency_ms": "uint64",
  "system_snapshot": "dict",
  "frozen_at": "uint64 (monotonic)"
}
```

### ConfirmationLevel

```
enum ConfirmationLevel { ANOMALY, DEGRADED, CONFIRMED }
```

### Adaptation

```json
{
  "name": "string",
  "action": "string",
  "revert_on_clear": "boolean",
  "apply": "callable",
  "revert": "callable | null"
}
```

### WatchdogState (shared with Safety Monitor)

See Safety Monitor NLSpec §10 — Data contracts for `WatchdogState` definition.

### WatchdogConfig (shared with Safety Monitor)

See Safety Monitor NLSpec §10 — Data contracts for `WatchdogConfig` definition.

The Failure Detection module does NOT own the Watchdog entity — it references
watchdogs by `name` only. The authoritative state (ARMED/FIRED/CLEARED) is
owned by Safety Monitor. The `WatchdogAdapter` in Failure Detection is a
logical projection that tracks confirmation counters per watchdog name.

---

## 12. Open questions

- Should DEGRADED ever trigger recovery directly (without reaching CONFIRMED)?
  Current design says no — but `wd_battery_critical` already bypasses via
  CFM-4 (immediate CONFIRMED for EXTERNAL).
- The hardware watchdog requirement (main loop) must be validated against
  the target platform (Jetson GPIO + STM32 or PMIC).

---

## 12. Definition of Done

- [ ] All built-in watchdogs implemented and registered at boot
- [ ] Confirmation levels (ANOMALY, DEGRADED, CONFIRMED) implemented and tested
- [ ] CFM-1 through CFM-6 tested
- [ ] EXTERNAL source confirmation bypass tested (immediate CONFIRMED)
- [ ] Per-watchdog DEGRADED adaptations implemented and tested
- [ ] Registration API implemented with NameConflict rejection for built-ins
- [ ] Spurious failure handling tested (SENSOR failure outside NAVIGATING)
- [ ] COMMS/EXTERNAL failure outside NAVIGATING triggers state machine
- [ ] Detection latency within 3× bound — CI-verifiable
- [ ] Failure injection test for each built-in watchdog
- [ ] Observability data verified (active_watchdogs, anomaly_count, latency)
- [ ] Hardware watchdog requirement documented for target platform
- [ ] Open questions resolved and documented
