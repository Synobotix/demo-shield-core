---
ID: DOC-SPEC-004
Revision: 1.0
Status: Draft
Author: Rémi Boivin
Approved by: (pending architectural review)
Last modified: 2026-05-26
---

# Recovery Strategy — NLSpec

Status: Draft
Owner: Platform
Last Updated: 2026-05-25
Related ADRs: ADR-003 (Event Bus SPOF — failure_confirmed et recovery_success/failed transitent par l'Event Bus; une panne du bus coupe le cycle de recovery)

---

## 1. Overview

### 1.1 Purpose
This spec describes how Shield Core **recovers from confirmed failures**.
It defines the strategy selection logic, plan execution model, and conditions
for returning to nominal operation or escalating to emergency landing.

It does NOT cover:
- Failure detection and confirmation (see Failure Detection NLSpec)
- Safety veto logic (see Safety Monitor NLSpec)
- Mission state machine transitions (see Mission State Machine NLSpec)
- Diagnostics health indicators (see Diagnostics Engine NLSpec)

### 1.2 Goals
- Every failure type has at least one recovery strategy defined
- Recovery plans are deterministic and re-playable
- Escalation path exists when recovery fails
- Recovery never blocks the main loop indefinitely

### 1.3 Non-Goals
- Guarantee successful recovery (some failures are unrecoverable)
- Predict recovery outcome before execution
- Learn or adapt strategies over time (all strategies are static)

---

## 2. Recovery flow

### 2.1 State machine integration

The recovery flow spans four states of the Mission State Machine:

```
S7 FAILED → S8 DETECTED → S9 DIAGNOSING → S10 RECOVERING → S4 NAVIGATING
                                              S10 RECOVERING → S11 ESCALATED → S5 LANDING
```

| State | Recovery role | Input | Output |
|---|---|---|---|
| S8 DETECTED | Failure report created, Recovery Manager notified | FailureReport (from Failure Detection) | failure_report |
| S9 DIAGNOSING | Root cause analysis, strategy selection | failure_report | diagnosis_report, selected_strategy |
| S10 RECOVERING | Plan execution, step-by-step | selected_strategy | recovery_success OR recovery_failed |

### 2.2 Timing constraint

The entire recovery path (S7 → S10 → S4 or S7 → S11) must complete within
**≤ 25% of the time before mission-critical condition** (e.g., battery depletion).
This is a relative constraint, provisionally bounded at 10 seconds absolute
for the demo — validated on target hardware.

---

## 3. Recovery strategy registry

### 3.1 Strategy schema

Each strategy is a named, parameterized plan registered at boot.

| Parameter | Type | Required | Default |
|---|---|---|---|
| `name` | string (unique) | Yes | — |
| `trigger_source` | enum (SENSOR, COMMS, SOFTWARE, EXTERNAL) or list | Yes | — |
| `trigger_watchdog` | string or list | No | ANY |
| `steps` | list of Step (see 3.2) | Yes | — |
| `max_duration_ms` | integer > 0 | Yes | — |
| `fallback_strategy` | string or null | No | null |
| `replay_safe` | boolean | No | true |

Registry order: built-in strategies are registered first (boot order), then
adapter strategies. When selecting a strategy, the first match wins. This
means adapter strategies cannot override built-in strategies. This is
intentional.

### 3.2 Step schema

Each step is an atomic recovery action with a measurable outcome.

| Parameter | Type | Required | Default |
|---|---|---|---|
| `name` | string | Yes | — |
| `action` | expression | Yes | — |
| `success_condition` | expression (evaluated after action) | Yes | — |
| `timeout_ms` | integer > 0 | Yes | — |
| `critical` | boolean | No | false |
| `rollback_action` | expression or null | No | null |

### 3.3 Built-in strategies

| Name | Triggers | Steps | Max duration | Fallback |
|---|---|---|---|---|
| `recover_imu` | wd_imu_stream (SENSOR) | 2 | 3000 ms | `land_immediately` |
| `recover_comms_ros` | wd_ros2_heartbeat (COMMS) | 2 | 5000 ms | `land_immediately` |
| `recover_comms_px4` | wd_px4_heartbeat (COMMS) | 2 | 8000 ms | `land_immediately` |
| `recover_action` | wd_action_timeout (SOFTWARE) | 2 | 3000 ms | `land_immediately` |
| `recover_slam` | wd_slam_confidence (SENSOR) | 2 | 5000 ms | `land_immediately` |
| `land_immediately` | ANY (fallback) | 2 | 5000 ms | null (terminal) |

**Note**: SLAM degradation was previously handled as a generic SENSOR failure
(`recover_imu`). With the Diagnostics Engine NLSpec now defined, `recover_slam`
is a dedicated strategy that resets the SLAM node and verifies relocalization.

---

## 4. Strategy details

### 4.1 `recover_imu` — IMU stream lost

| Step | Action | Success condition | Timeout | Critical | Rollback |
|---|---|---|---|---|---|
| 1 | Request IMU reset from PX4 | imu_stream_active == True | 2000 ms | false | null |
| 2 | Cross-check attitude with secondary estimator | attitude_error < 5° | 1000 ms | true | null |

### 4.2 `recover_comms_ros` — ROS 2 heartbeat lost

This strategy applies when communication is **intermittent** (auto_clear
watchdog restores on heartbeat). If the link is fully dead, the strategy
will fail and fall back to `land_immediately`.

| Step | Action | Success condition | Timeout | Critical | Rollback |
|---|---|---|---|---|---|
| 1 | Restart ROS 2 bridge node | ros2_bridge_ready == True | 3000 ms | false | null |
| 2 | Verify critical topic reception | all_critical_topics_active == True | 2000 ms | true | null |

### 4.3 `recover_comms_px4` — PX4 heartbeat lost

This strategy applies when communication is **intermittent** (link drops
and reconnects). If the PX4 link is fully dead:
- MAVLink commands cannot reach PX4 (the link is down)
- Recovery requires hardware reset of the PX4 via Safety Monitor's
  dedicated GPIO line (pulse PX4 reset pin), NOT a MAVLink command

| Step | Action | Success condition | Timeout | Critical | Rollback |
|---|---|---|---|---|---|
| 1 | Pulse PX4 hardware reset pin via Safety Monitor GPIO | px4_heartbeat_received | 5000 ms | false | null |
| 2 | Wait for PX4 reconnection and state sync | px4_state == STANDBY | 3000 ms | true | null |

### 4.4 `recover_action` — Action timeout

| Step | Action | Success condition | Timeout | Critical | Rollback |
|---|---|---|---|---|---|
| 1 | Retry the failed action (same parameters) | action_completed == True | 2× original timeout | false | null |
| 2 | If retry failed, query system health for cause | health_report_received == True | 500 ms | false | null |

### 4.5 `recover_slam` — SLAM confidence lost

Triggered when `localization_confidence` drops below 0.3 for 3 consecutive
cycles (see Diagnostics Engine NLSpec §5.1).

| Step | Action | Success condition | Timeout | Critical | Rollback |
|---|---|---|---|---|---|
| 1 | Reset SLAM node via DiagnosticsPort | localization_confidence >= 0.3 | 3000 ms | false | null |
| 2 | Verify relocalization confidence >= 0.6 | localization_confidence >= 0.6 | 2000 ms | true | null |

### 4.6 `land_immediately` — Emergency fallback

| Step | Action | Success condition | Timeout | Critical | Rollback |
|---|---|---|---|---|---|
| 1 | Set landing zone to current GPS position | landing_zone_defined | 500 ms | true | null |
| 2 | Execute emergency landing via Safety Monitor | altitude < 0.1 m | 4500 ms | true | null |

**Note**: Landing zone is the current GPS position. "Nearest safe zone"
detection is not implemented in this version — it requires a pre-loaded
terrain map and safe-zone database, which is outside the current scope.

---

> **Req ID: RS-01** — Recovery sélectionnée selon le type. Stratégie correcte pour chaque type.

## 5. Strategy selection

When a failure is confirmed (S8 DETECTED → S9 DIAGNOSING), the Recovery
Manager selects a strategy as follows:

```
1. Match trigger_watchdog against confirmed failure's watchdog_id
   → exact match wins
2. Match trigger_source against confirmed failure's source
   → first matching strategy wins (registry order)
3. If no match: use `land_immediately`
```

### Selection rules

- [SEL-1] If `land_immediately` is selected, skip S9 DIAGNOSING entirely
  (transition directly S8 → S10 → execute land).
- [SEL-2] If battery_level < 10%, skip to `land_immediately` regardless
  of strategy selection (approaching critical power).
> **Req ID: RS-04** — Échec de reprise → ESCALATED. Transition RECOVERING → ESCALATED.

- [SEL-3] If a strategy fails (critical step fails or timeout), use its
  `fallback_strategy`. If fallback is null, escalate to S11 ESCALATED.
- [SEL-4] Nested fallback is allowed but limited to 2 levels (strategy →
  fallback → land_immediately). Deeper nesting is rejected at registration.

---

## 6. Plan execution model

> **Req ID: RS-02** — Recovery plan exécuté pas à pas. Succès/échec par étape.

### 6.1 Step execution

Steps within a strategy are executed sequentially. The Recovery Manager:

1. Executes the step's `action`
2. Waits up to `step.timeout_ms` for `success_condition` to become true
3. If success_condition is true within timeout → proceed to next step
4. If success_condition is false after timeout:
   - If `step.critical == true` → strategy fails immediately
   - If `step.critical == false` → execute `step.rollback_action` if defined,
     then proceed to next step (or fail strategy if no remaining steps)

### 6.2 Plan replay

Every recovery plan execution is recorded as a sequence of (action, result, timestamp)
pairs. This sequence can be replayed later via the Simulation Adapter.

Replay mechanism:
- All recovery actions go through a `RecoveryPort` interface
- In simulation mode, the Simulation Adapter implements this port with
  stubs that simulate hardware responses
- In real mode, the same port calls the actual hardware (PX4, ROS 2, etc.)
- This ensures replay is isolated from real hardware: the replay reads
  recorded inputs and replays them against the Simulation Adapter, not
  the real system

- [RPL-1] A recovery plan must produce the same results when replayed with
  the same inputs (deterministic). This is verified in CI via simulation.
- [RPL-2] External dependencies (time, sensor state at execution time) are
  captured in the replay log to allow accurate simulation.
- [RPL-3] `replay_safe = false` strategies are not replayed (e.g., strategies
  that modify persistent state).

### 6.3 Concurrency

> **Req ID: RS-03** — Une reprise → file unique. Nouvelle reprise bloquée si en cours.

- [REC-1] Only one recovery plan executes at a time. A second confirmed
  failure during recovery is evaluated:
  - If the same watchdog triggers again: strategy likely failed → escalate
    to S11 ESCALATED immediately.
  - If a **different** watchdog triggers: queue the new failure as a
    diagnostic event. Recovery continues on the current plan. After
    recovery completes (success or failure), the queued failure is evaluated.
  - If the queue exceeds 1 pending plan anyway: escalate to S11 ESCALATED.
- [REC-2] Recovery runs in a separate thread (Recovery Worker), not in the
  main loop. The main loop continues to monitor safety conditions during
  recovery.
- [REC-3] If a safety veto fires during recovery, recovery is aborted and
  the system escalates to S11 ESCALATED.

---

## 7. Guards

| ID | Guard | Evaluated by | When |
|---|---|---|---|
| G300 | `active_recovery == False` | Recovery Manager | Before starting a new plan |
| G310 | `selected_strategy != None` | Recovery Manager | At end of DIAGNOSING |
| G320 | `recovery_queue_depth ≤ 1` | Recovery Manager | Before queueing a second plan |

---

## 8. Failure injection

The Recovery Manager exposes for simulation/demo mode:

```
inject_recovery_scenario(strategy_name: str, step_fail_at: int | null) -> Result
  # Executes the named strategy but forces step at index step_fail_at to fail.
  # If step_fail_at is null, the strategy runs normally (for happy-path testing).
  # After injection, the system follows the normal recovery flow.

simulate_strategy_timeout(strategy_name: str) -> Result
  # Makes the named strategy appear to exceed max_duration_ms,
  # triggering fallback or escalation.
```

Injection test requirements:
- Each built-in strategy can be triggered via `inject_recovery_scenario`
- Happy path (step_fail_at = null): strategy completes, system returns to S4 NAVIGATING
- Failure path (step_fail_at = critical step): strategy falls back or escalates
- Strategy timeout triggers fallback correctly
- Same watchdog during recovery → immediate escalation
- Different watchdog during recovery → queued, evaluated after current plan

---

## 9. Observability

Recovery Manager exposes:

- `active_strategy` — currently executing strategy name, or null
- `active_step` — current step index and name
- `last_recovery_result` — success or failure with duration
- `recovery_count` — total recovery attempts since last boot
- `recovery_success_rate` — ratio of successful recoveries
- `recovery_queue_depth` — pending recovery plans
- `strategy_registry` — all registered strategies with their triggers

---

## 10. Data contracts

### RecoveryStrategy

```json
{
  "name": "string (unique)",
  "trigger_source": ["enum (SENSOR, COMMS, SOFTWARE, EXTERNAL)"],
  "trigger_watchdog": ["string"] | null,
  "steps": ["RecoveryStep"],
  "max_duration_ms": "uint64 > 0",
  "fallback_strategy": "string | null",
  "replay_safe": "boolean (default: true)"
}
```

### RecoveryStep

```json
{
  "name": "string",
  "action": "expression",
  "success_condition": "expression",
  "timeout_ms": "uint64 > 0",
  "critical": "boolean (default: false)",
  "rollback_action": "expression | null"
}
```

### StepResult

```json
{
  "step_name": "string",
  "success": "boolean",
  "duration_ms": "uint64",
  "error": "string | null",
  "timestamp": "uint64 (monotonic)"
}
```

### PlanResult

```
enum PlanResult { SUCCESS, FAILED, TIMEOUT, ESCALATED }
```

### RecoveryQueue

```json
{
  "active_plan": "RecoveryPlan | null",
  "pending_queue": ["FailureReport"],
  "queue_depth_max": "uint64 (fixed: 1)"
}
```

---

## 11. Open questions

- Cross-check thresholds (attitude_error < 5°) are provisional — must be
  validated against actual sensor noise.
- `land_immediately` step 1 uses current GPS position. What if GPS is the
  failed sensor? The fallback is to land at the last known good position
  (before GPS loss). This needs the Diagnostics Engine to provide
  `last_known_good_position`.

---

## 12. Definition of Done

- [ ] All 6 built-in strategies registered at boot
- [ ] Strategy selection logic implemented and tested (SEL-1 through SEL-4)
- [ ] Each strategy step executes with correct timeout and success condition
- [ ] Critical step failure triggers fallback or escalation
- [ ] Plan replay: recorded execution is re-playable via Simulation Adapter
- [ ] RPL-1 through RPL-3 tested
- [ ] Concurrency rules tested (REC-1 through REC-3)
- [ ] Same watchdog during recovery → immediate escalation
- [ ] Different watchdog during recovery → queued for post-recovery
- [ ] Failure injection: happy path and failure path for each strategy
- [ ] `land_immediately` is reachable from every other strategy as fallback
- [ ] `recover_slam` tested: SLAM confidence injection → reset → relocalization verify
- [ ] Observability data verified (active_strategy, last_recovery_result, recovery_queue_depth)
- [ ] Open questions resolved and documented
