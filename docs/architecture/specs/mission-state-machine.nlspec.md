---
ID: DOC-SPEC-003
Revision: 1.0
Status: Draft
Author: Rémi Boivin
Approved by: (pending architectural review)
Last modified: 2026-05-26
---

# Mission State Machine — NLSpec

Status: Draft
Owner: Platform
Last Updated: 2026-05-25
Related ADRs: ADR-003 (Event Bus SPOF — tous les triggers de transition transitent par l'Event Bus; une panne fige la machine à états), ADR-004 (Safety > Policy — G10 bypass pour transitions d'urgence S10→S11 et S11→S5)

---

## 1. Overview

### 1.1 Purpose
This spec describes the **mission lifecycle state machine** of Shield Core.
It governs the transitions between all system states from idle to mission
completion, including failure detection and recovery paths.

It does NOT cover:
- Safety monitor logic (spec separate)
- Diagnostics engine (spec separate)
- Metrics collection (spec separate)
- Policy engine (spec separate)

### 1.2 Goals
- Deterministic state transitions under all conditions
- Every transition is logged and traceable
- Recovery paths are fully specified, not improvised at runtime
- Guards prevent invalid transitions before they happen

### 1.3 Non-Goals
- Real-time scheduling policy (see runtime-model.md)
- Hardware-specific timing calibration
- Operator UI behavior

---

> **Req ID: MSM-01** — 12 états définis. Tous les états accessibles.

## 2. States (closed set)

The list below is exhaustive. Any state not listed here does not exist
in this state machine. No additional states may be added without ADR.

| ID | Name | Description | Terminal |
|---|---|---|---|
| S0 | BOOT | System starting. No modules initialized yet. | No |
| S1 | IDLE | Ready. No mission loaded. No system armed. | No |
| S2 | ARMED | Drone armed, motors live. Waiting for takeoff command. | No |
| S3 | TAKEOFF | Drone ascending to operational altitude. | No |
| S4 | NAVIGATING | Mission in progress — following waypoints or active objective. | No |
| S5 | LANDING | Drone descending to land. | No |
| S6 | COMPLETED | Mission ended successfully. System idle but armed state released. | Yes |
| S7 | FAILED | Runtime failure detected during nominal mission. | No |
| S8 | DETECTED | Recovery system has identified a failure. | No |
| S9 | DIAGNOSING | Recovery system is analyzing the failure. | No |
| S10 | RECOVERING | Recovery plan is being executed. | No |
| S11 | ESCALATED | Recovery has failed. Emergency landing initiated. | No |

### 2.1 State data

Each state may carry associated data. Data is reset on state entry unless specified.

| State | Carried data | Persistence |
|---|---|---|
| S0 BOOT | — | — |
| S1 IDLE | last_mission_result (S6 or S7) | Persists until next mission start |
| S2 ARMED | arm_timestamp | Set once on entry |
| S3 TAKEOFF | target_altitude, takeoff_timestamp | Reset on entry |
| S4 NAVIGATING | active_objective, waypoints_remaining, mission_start_time | Set on entry from TAKEOFF |
| S5 LANDING | land_reason (NOMINAL or EMERGENCY), land_timestamp | Set on entry |
| S6 COMPLETED | completion_timestamp, mission_summary | Set on entry |
| S7 FAILED | failure_cause, failure_timestamp, frozen_mission_snapshot | Set on entry — snapshot is immutable |
| S8 DETECTED | failure_report | Set on entry from RULE-3 |
| S9 DIAGNOSING | diagnosis_report, candidate_strategies | Accumulated during DIAGNOSING |
| S10 RECOVERING | active_recovery_plan, recovery_start_time | Set on entry |
| S11 ESCALATED | escalation_cause, escalation_timestamp | Set on entry |

---

## 3. Transitions

> **Req IDs: MSM-02, MSM-04** — Transitions valides (NAVIGATING → LANDING OK). S7 FAILED → S8 DETECTED obligatoire (pas de FAILED → NAVIGATING direct).

### 3.1 State transition table

| From | To | Trigger | Guards | Actions |
|---|---|---|---|---|
| S0 BOOT | S1 IDLE | `init_complete` | — | A10, A20 |
| S1 IDLE | S2 ARMED | `arm()` | G10, G20, G30, G40 | A30, A40 |
| S2 ARMED | S3 TAKEOFF | `takeoff(altitude)` | G10, G20, G50, G60 | A30, A50 |
| S3 TAKEOFF | S4 NAVIGATING | `altitude_reached` | G10, G70 | A30, A60 |
| S4 NAVIGATING | S5 LANDING | `land()` OR `objective_complete` | G10, G50 | A30, A70 |
| S5 LANDING | S6 COMPLETED | `landed` | — | A30, A80 |
| S6 COMPLETED | S1 IDLE | `reset()` | — | A30, A90 |
| S4 NAVIGATING | S7 FAILED | ANY watchdog trigger | — | A30, A100, A110 |
| S7 FAILED | S8 DETECTED | `failure_confirmed` | — | A30, A120 |
| S8 DETECTED | S9 DIAGNOSING | `diagnose()` | — | A30, A130 |
| S9 DIAGNOSING | S10 RECOVERING | `strategy_selected` | G80 | A30, A140 |
| S10 RECOVERING | S4 NAVIGATING | `recovery_success` | G10, G70 | A30, A150 |
| S10 RECOVERING | S11 ESCALATED | `recovery_failed` OR `recovery_timeout` | — | A30, A160 |
| S11 ESCALATED | S5 LANDING | `emergency_land` | — | A30, A170 |

### 3.2 State diagram

```mermaid
stateDiagram-v2
    S0_BOOT --> S1_IDLE : init_complete
    S1_IDLE --> S2_ARMED : arm()
    S2_ARMED --> S3_TAKEOFF : takeoff(altitude)
    S3_TAKEOFF --> S4_NAVIGATING : altitude_reached
    S4_NAVIGATING --> S5_LANDING : land() / objective_complete
    S5_LANDING --> S6_COMPLETED : landed
    S6_COMPLETED --> S1_IDLE : reset()
    S4_NAVIGATING --> S7_FAILED : watchdog trigger
    S7_FAILED --> S8_DETECTED : failure_confirmed
    S8_DETECTED --> S9_DIAGNOSING : diagnose()
    S9_DIAGNOSING --> S10_RECOVERING : strategy_selected
    S10_RECOVERING --> S4_NAVIGATING : recovery_success
    S10_RECOVERING --> S11_ESCALATED : recovery_failed / timeout
    S11_ESCALATED --> S5_LANDING : emergency_land

    note right of S4_NAVIGATING : Nominal path\n→ LANDING or\n→ FAILED
    note right of S10_RECOVERING : Recovery outcome\n→ back to NAVIGATING\n→ or ESCALATED
```

> **Req ID: MSM-03** — Transitions invalides bloquées (NAVIGATING → ARMED → erreur).

### 3.3 Forbidden transitions (must never occur)

| From | To | Enforced by | Why forbidden |
|---|---|---|---|
| Any state | Any state | Code assertion | Direct transition without trigger — impossible by design |
| S1 IDLE | S4 NAVIGATING | Code assertion | Bypasses ARMED + TAKEOFF sequence |
| S4 NAVIGATING | S2 ARMED | Code assertion | Cannot re-arm mid-mission |
| S5 LANDING | S4 NAVIGATING | Code assertion | Once landing, cannot resume mission |
| S6 COMPLETED | Any non-S1 | Code assertion | Terminal state — explicit reset required |
| S11 ESCALATED | Any non-S5 | Code assertion | Once escalated, only emergency landing is valid |
| S7 FAILED | S4 NAVIGATING | Code assertion | Must pass through recovery path |
| S8 DETECTED | S4 NAVIGATING | Code assertion | Must be diagnosed first |
| S3 TAKEOFF | S5 LANDING | Code assertion | Abort during takeoff must pass through FAILED |

Forbidden transitions are enforced at **compile/init time** via assertions in the transition routing table. If a forbidden transition fires at runtime, it is an InvariantViolation (see Section 7).

---

## 4. Guards

A guard is a precondition that MUST be true for the transition to fire.
If any guard is false, the transition is rejected and the caller receives
a `GuardRejected` response with the guard ID. The system state does not change.

There is no "silent drop" — every guard rejection is communicated.

| ID | Guard | Evaluated by | Applied to transitions |
|---|---|---|---|
| G10 | `safety_veto == False` | Safety Monitor | All transitions EXCEPT S10→S11 and S11→S5 |
| G20 | `battery_level > 20%` | Diagnostics (HealthIndicator) | S1→S2, S2→S3 |
| G30 | `gps_fix_quality >= 2` | Diagnostics | S1→S2 |
| G40 | `imu_calibration == OK` | Diagnostics | S1→S2 |
| G50 | `watchdog_all_green == True` | Safety Monitor | S2→S3, S4→S5 |
| G60 | `altitude_setpoint_defined == True` | Application | S2→S3 |
| G70 | `localization_confidence >= 0.6` | Diagnostics | S3→S4, S10→S4 |
| G80 | `recovery_plan != None` | Recovery Manager | S9→S10 |

### G10 exception — Safety override

G10 (`safety_veto == False`) does NOT apply to:
- S10 RECOVERING → S11 ESCALATED
- S11 ESCALATED → S5 LANDING

**Rationale**: These transitions are safety-critical paths. If a safety veto
could block an emergency landing, the system could remain in flight without
a valid recovery path. Safety override is intentional.

### Guard failure behavior

**On `arm()` or `takeoff()` (interactive triggers):**
- Transition is rejected
- The caller receives a `GuardRejected(response)` containing:
  `{ guard_id, current_state, rejected_at (timestamp), system_health_snapshot }`
- System remains in current state
- The rejection is logged with guard ID, timestamp, and current health snapshot

**On nominal operation guards (G10, G50, G70 evaluated during runtime):**
- Guard failure is treated as a system health event
- The relevant module (Safety, Diagnostics) emits an event
- If the condition persists for more than 3 consecutive evaluation cycles,
  a watchdog trigger fires → transition to S7 FAILED

### Battery depletion during NAVIGATING

G20 is only checked at `arm()` and `takeoff()` — it is an entry precondition.
Once in S4 NAVIGATING, battery level is monitored continuously by Safety Monitor.
If battery drops below 10%, Safety Monitor triggers a watchdog → S7 FAILED.
This is NOT handled by G20 — it is handled by the Safety context (spec separate).

---

## 5. Actions

Actions are side effects executed DURING a transition, ordered sequentially.
Actions are numbered by paliers (A10, A20...) to allow future insertions
without renumbering.

### 5.1 Rollback policy

If a non-critical action fails, the transition is rolled back:
1. The state machine reverts to the source state
2. Each successfully completed action has a corresponding **rollback action**
   that reverses its effect (see 5.3 Rollback actions)
3. The failure is logged with the action ID, error details, and partial state

If a **Critical** action fails:
- **No rollback.** The system enters a HALT state immediately.
- HALTs are operator-recoverable only (physical reset required).
- Critical actions are marked with ⚠️ in the action table.

### 5.2 Action table

| ID | Action | Responsibility | Failure behavior | Rollback action |
|---|---|---|---|---|
| A10 | Initialize system modules | Platform | Blocking — system cannot proceed | A11 |
| A20 | Load default configuration | Config | Blocking — system cannot proceed | — |
| A30 | Log transition (from, to, trigger, timestamp, guard_results) | Transition Logger | Non-critical — log best-effort | — |
| A40 | Send arm command via ControlPort | Orchestrator → Adapter | Rollback | A41 disarm |
| A50 | Send takeoff command via ControlPort | Orchestrator → Adapter | Rollback | A51 disarm |
| A60 | Set mission objective active | Mission State Machine | State remains TAKEOFF | — |
| A70 | Send land command via ControlPort | Orchestrator → Adapter | State remains NAVIGATING | — |
| A80 | Mark mission completed, release resources | Mission State Machine | Non-critical | — |
| A90 | Clear mission state, reset counters | Mission State Machine | Non-critical | — |
| A100 | ⚠️ Freeze mission state snapshot | Transition Logger | Critical — must succeed | — |
| A110 | ⚠️ Log failure cause with full context | Transition Logger | Critical — must succeed | — |
| A120 | ⚠️ Create failure report, notify Recovery Manager | Failure Detector | Critical — must succeed | — |
| A130 | ⚠️ Invoke diagnostics to analyze failure cause | Diagnostics Engine | Critical — must succeed | — |
| A140 | Execute first step of recovery plan | Recovery Plan Executor | Rollback to S9 DIAGNOSING | A141 abort recovery plan |
| A150 | Restore mission from frozen snapshot | Mission State Machine | Return to S1 IDLE | — |
| A160 | ⚠️ Escalate to emergency protocol | Safety Monitor | Critical — must succeed | — |
| A170 | ⚠️ Execute emergency landing | Safety Monitor via ControlPort | Critical — must succeed | — |

### 5.3 Rollback actions

| Rollback ID | Reverses | What it does |
|---|---|---|
| A11 | A10 | Partial teardown of initialized modules |
| A41 | A40 | Send disarm command via ControlPort |
| A51 | A50 | Send disarm command via ControlPort (emergency landing if airborne) |
| A141 | A140 | Abort current recovery plan, mark strategy as failed |

---

## 6. Invariants (immutable rules)

These rules must never be violated. Changing one requires ADR.

- [RULE-1] Every state transition is logged with (from, to, trigger, timestamp, guard_results).
- [RULE-2] From S4 NAVIGATING, the only valid outgoing transitions are to S5 LANDING or S7 FAILED.
- [RULE-3] S7 FAILED must always transit to S8 DETECTED — never directly to any other state.
- [RULE-4] S11 ESCALATED can only transit to S5 LANDING.
- [RULE-5] A guard failure never changes the current state.
- [RULE-6] Terminal states (S6 COMPLETED) cannot receive external triggers except `reset()`.
- [RULE-7] Two transitions cannot fire simultaneously — the state machine is single-threaded.
- [RULE-7a] While a transition is in progress (from `fire()` call to state change commit), any new trigger is **queued** in a single-slot incoming queue. The queue holds at most one pending trigger.
- [RULE-7b] If a trigger arrives while the queue is already occupied, the new trigger is **dropped** and the caller receives a `Busy` response. Dropped triggers are logged with trigger name, timestamp, and reason.
- [RULE-7c] Trigger priority: `failure_confirmed` > `recovery_*` > all others. If the queue contains a lower-priority trigger and a higher-priority one arrives, the lower is evicted (dropped, logged) and replaced.
- [RULE-7d] After a transition completes (success, rollback, or HALT), the queued trigger (if any) is dequeued and processed immediately, unless the system entered HALT.
- [RULE-7e] If the system entered HALT during the transition, the queue is flushed. No further triggers are processed until physical reset.
- [RULE-7f] If a `recovery_success` trigger is evicted by a higher-priority trigger (e.g., `failure_confirmed`), the eviction is logged AND the current recovery plan is NOT re-executed. The escalation path (S11 ESCALATED → S5 LANDING) is activated directly. This prevents infinite `recovery → failure → recovery → failure` oscillation.
- [RULE-8] Recovery path (S7..S11) can only return to S4 NAVIGATING via S10 RECOVERING success.
- [RULE-9] G10 (safety_veto) is bypassed for S10→S11 and S11→S5 transitions.
- [RULE-10] A Critical action failure (⚠️) bypasses rollback and enters HALT immediately.

---

## 7. Failure model

| Failure class | Behavior | Example |
|---|---|---|
| GuardRejected | Transition dropped, caller notified via GuardRejected response | Battery too low for arm |
| ActionFailed (non-critical) | Transition rolled back, rollback actions executed, state returns to source | Arm command timeout |
| ActionFailed (critical / ⚠️) | **No rollback** — system enters HALT state | Emergency landing fails |
| InvariantViolation | System-wide alert, operator notification | Forbidden transition detected at runtime |

### HALT state behavior

HALT is not a state machine state — it is a system-wide safe state triggered
when a Critical action fails. In HALT:
- All non-essential modules are stopped
- The last known state, transition attempt, and failure details are persisted
- Recovery requires physical operator intervention (power cycle + log analysis)

---

> **Req ID: MSM-05** — Transition horodatée et tracée. Timestamp présent dans le log.

## 8. Observability

Each state machine instance exposes:

- `current_state` — the active state ID
- `last_transition` — (from, to, trigger, timestamp, guards_passed, guards_failed)
- `transition_count` — total transitions since last boot
- `in_recovery` — boolean, true when in S8..S11 (recovery active)
- `failure_count` — total failures since last boot
- `halted` — boolean, true if system is in HALT

These are available via the Diagnostics port for dashboard and telemetry.

---

## 9. Data contracts

### GuardRejected

```json
{
  "guard_id": "string",
  "current_state": "StateId",
  "rejected_at": "uint64 (monotonic)",
  "system_health_snapshot": {
    "battery_level": "float",
    "gps_fix_quality": "uint8",
    "imu_health": "float",
    "localization_confidence": "float"
  }
}
```

### TransitionLogEntry

```json
{
  "from": "StateId",
  "to": "StateId",
  "trigger": "string",
  "timestamp": "uint64 (monotonic)",
  "guard_results": [
    {
      "guard_id": "string",
      "passed": "boolean",
      "rejected_at": "uint64 | null"
    }
  ],
  "action_results": [
    {
      "action_id": "string",
      "success": "boolean",
      "error": "string | null",
      "critical_failure": "boolean"
    }
  ]
}
```

### StateId

```
enum StateId {
  S0_BOOT, S1_IDLE, S2_ARMED, S3_TAKEOFF, S4_NAVIGATING,
  S5_LANDING, S6_COMPLETED, S7_FAILED, S8_DETECTED,
  S9_DIAGNOSING, S10_RECOVERING, S11_ESCALATED
}
```

### ActionResult

```json
{
  "success": "boolean",
  "error": "string | null",
  "critical_failure": "boolean"
}
```

---

## 10. Open questions

- Should recovery from S11 ESCALATED ever be possible without manual reset?
  Current design says no — but hardware-specific operators may disagree.
- What is the exact threshold for `localization_confidence >= 0.6` (G70)?
  Must be validated against SLAM system in simulation.
- A41 and A51 both send "disarm" — is the behavior identical or context-dependent?
  A51 must handle the case where the drone is already airborne.

---

## 10. Definition of Done

- [ ] All 12 states implemented and tested
- [ ] All transitions verified with guard conditions
- [ ] G10 exception (safety override) tested explicitly
- [ ] Forbidden transitions explicitly tested (assertion framework)
- [ ] Invariant RULE-1 through RULE-10 tested
- [ ] Failure modes tested (GuardRejected, ActionFailed, Critical → HALT)
- [ ] Rollback actions tested for each non-critical action
- [ ] Observability data verified via diagnostics port
- [ ] Open questions resolved and documented
