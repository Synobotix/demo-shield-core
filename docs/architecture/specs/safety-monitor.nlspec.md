---
ID: DOC-SPEC-001
Revision: 1.0
Status: Draft
Author: Rémi Boivin
Approved by: (pending architectural review)
Last modified: 2026-05-26
---

# Safety Monitor — NLSpec

Status: Draft
Owner: Platform
Last Updated: 2026-05-25
Related ADRs: ADR-004 (Safety > Policy — priorité des conditions Safety sur les règles Policy), ADR-003 (Event Bus SPOF — veto events transitent par l'Event Bus)

---

## 1. Overview

### 1.1 Purpose
This spec describes the **Safety Monitor** — the module that enforces
runtime safety guarantees. It manages watchdog timers, evaluates safety
conditions, and holds the authority to veto any command that would put
the system in an unsafe state.

It does NOT cover:
- Failure confirmation logic (see Failure Detection NLSpec)
- Recovery actions after failure (see Recovery NLSpec)
- Mission state machine (see Mission State Machine NLSpec)
- Health indicator computation (see Diagnostics Engine NLSpec)

### 1.2 Goals
- Any unsafe command is vetoed before it reaches hardware
- Watchdog timers fire with bounded accuracy
- Safety Monitor never blocks the main loop
- Every veto and watchdog fire is observable and traceable

### 1.3 Non-Goals
- Pattern matching or failure confirmation (owned by Failure Detection)
- Mission-level decision making
- Hardware-level fail-safe (e.g., STM32 independent watchdog)

---

## 2. Ownership boundary

Per the Failure Detection NLSpec Section 2:

| Owns | Examples | Does NOT own |
|---|---|---|
| Watchdog timer management | ARMED → FIRED lifecycle, timeout tracking, heartbeat monitoring | Pattern matching (3/5 cycles), cross-source correlation |
| Safety Veto evaluation | Command validation against active safety conditions | Failure classification (DEGRADED/CRITICAL/TERMINAL) |
| Safety condition registry | Condition storage, enable/disable | Recovery strategy selection |

**Data flow**:
- Safety Monitor emits `watchdog_fired(name)` → consumed by Failure Detection
- Safety Monitor evaluates veto on every command → returns `allow` or `veto(reason)`
- Failure Detection emits `adaptation(name, action)` → consumed by Orchestrator

---

## 3. Watchdog timer management

> **Req ID: SF-01** — Watchdog timeout → veto. Veto émis dans le temps imparti.

### 3.1 Watchdog lifecycle (owned here, evaluated by Failure Detection)

```
UNREGISTERED → REGISTERED → ARMED → FIRED → CLEARED → ARMED
                              ARM → CLEARED (normal reset)
                              FIRED → RESET (operator ack)
```

| Transition | Trigger | Action |
|---|---|---|
| UNREGISTERED → REGISTERED | `register_watchdog(name, config)` | Add to watchdog registry |
| REGISTERED → ARMED | `arm_watchdog(name)` | Start timer |
| ARMED → FIRED | Timer reaches timeout_ms | Emit `watchdog_fired(name)` to Event Bus |
| ARMED → CLEARED | `clear_watchdog(name)` OR heartbeat received | Reset timer to 0 |
| FIRED → CLEARED | `clear_watchdog(name)` (operator acknowledges) | Reset timer, log |
| FIRED → RESET | System reset or watchdog re-init | Full reinitialization |

### 3.2 Watchdog registry

All watchdogs are stored in a registry owned by Safety Monitor.

```
WatchdogRegistry:
  - built_in: [Watchdog]  # Immutable after boot
  - adapter: [Watchdog]   # Registered by adapters at init
  - by_name: {str: Watchdog}  # Fast lookup for veto eval
```

Rules:
- Built-in watchdogs are registered at boot and cannot be removed
- Adapter watchdogs are registered during initialization (see Failure Detection NLSpec 4.4)
- All watchdogs have a unique name validated at registration

### 3.3 Heartbeat monitoring

For COMMS watchdogs (`wd_ros2_heartbeat`, `wd_px4_heartbeat`):

- A heartbeat is a periodic message received from the external system
- If no heartbeat is received within `timeout_ms` since the last one,
  the watchdog transitions to FIRED
- The heartbeat counter resets on each received message
- Heartbeat reception is logged at DEBUG level

```
On heartbeat_received(name):
  watchdog = registry.by_name[name]
  if watchdog.config.auto_clear and watchdog.state == FIRED:
    clear_watchdog(name)
  else:
    watchdog.timer.reset()
```

### 3.4 Watchdog configuration (extended)

The `auto_clear` parameter extends the watchdog config from Failure Detection NLSpec 4.2:

| Parameter | Type | Required | Default |
|---|---|---|---|
| `auto_clear` | boolean | No | false |

When `auto_clear = true`: a FIRED watchdog automatically returns to ARMED
when a heartbeat is received (COMMS watchdogs only). This allows transient
comms loss to self-heal without operator intervention.

---

## 4. Safety conditions

A safety condition is a boolean rule evaluated before a command is executed.
If any active condition evaluates to False, the command is vetoed.

> **Req IDs: SF-02, SF-03** — Altitude max → BLOCK, Batterie min → BLOCK. Commande rejetée si seuil dépassé.

### 4.1 Condition configuration

| Parameter | Type | Required | Default |
|---|---|---|---|
| `name` | string (unique) | Yes | — |
| `condition` | expression | Yes | — |
| `scope` | enum (ALL, FLIGHT, ARM_ONLY) | Yes | ALL |
| `severity` | enum (WARN, BLOCK) | Yes | BLOCK |
| `enabled` | boolean | No | true |

### 4.2 Built-in conditions

These conditions are registered at boot and cannot be disabled unless
explicitly stated.

| Name | Condition | Scope | Severity | Configurable |
|---|---|---|---|---|
| `sc_battery_min` | battery_level > 10% | ALL | BLOCK | threshold |
| `sc_altitude_max` | altitude < max_altitude | FLIGHT | BLOCK | max_altitude |
| `sc_velocity_max` | linear_velocity < max_linear AND angular_velocity < max_angular | FLIGHT | BLOCK | max_linear, max_angular |
| `sc_geofence` | position inside geofence_polygon | FLIGHT | BLOCK | geofence_polygon |
| `sc_safety_veto` | operator_safety_stop == False | ALL | BLOCK | No (hard override) |

#### `sc_safety_veto` trigger

`sc_safety_veto` is set by **both** of the following (at least one required to activate):
1. **Dedicated GPIO input** on the companion computer (hardware stop)
2. **ROS 2 topic** `/safety_stop` (software stop, published by operator dashboard)

The condition is True (active veto) if EITHER source is asserted.
This means a hardware stop signal cannot be overridden by software.

### 4.3 Adapter-registered conditions

Adapters may register additional safety conditions at initialization.

Rules:
- Names must be unique; built-in condition names cannot be used
- Adapter conditions have a severity cap: they are **WARN-only by default**.
  An adapter condition cannot register with BLOCK severity unless explicitly
  approved in the adapter's own spec.
- Condition expressions are validated at registration: reference to
  non-existent health indicators is rejected.

---

## 5. Safety Veto

### 5.1 Veto evaluation flow

> **Req ID: SF-04** — Safety évalué sur chaque commande. 100% des commandes passent par evaluate().

Every command received by the Orchestrator passes through Safety Monitor
before execution:

```
Command received
  → Safety Monitor evaluates all enabled conditions matching the command scope
  → If ALL conditions pass: command allowed, forwarded to Adapter
  → If ANY condition fails with BLOCK severity: command vetoed,
    `VetoResponse { command, vetoed_by: [condition_names], timestamp }` emitted
  → If ANY condition fails with WARN severity: command allowed,
    warning logged and emitted as event
```

### 5.2 Veto rules

- [VTO-1] Safety Monitor evaluates veto BEFORE the command reaches any adapter.
- [VTO-2] A BLOCK veto is final — no other module can override it.
- [VTO-3] A WARN veto is informational — the command still executes.
- [VTO-4] `sc_safety_veto` (operator stop) is always evaluated, even during
  recovery. It is the only condition that cannot be bypassed.
- [VTO-5] [Req ID: SF-05] Veto evaluation must complete within **≤ 5% of the available cycle time**
  (relative constraint, see runtime-model.md). This is a **provisional** target
  — it will be validated on the target hardware. If evaluation exceeds this
  bound, the result defaults to WARN (command allowed, timeout logged).
  Exception: commands `land` and `emergency_land` always pass through BLOCK
  regardless of timeout (safety-critical path bypass).
- [VTO-6] Every veto is logged with the command, the failing condition(s),
  and the system state at the time of veto.

### 5.3 Known limitation — no defense in depth

Safety Monitor evaluates veto at one point: before the command reaches the
adapter. There is no second evaluation on the adapter's output. If the
adapter transforms or ignores the command, Safety Monitor does not detect it.

This is an accepted limitation for the demo version. Future versions may
add telemetry-based cross-checking (compare commanded vs actual state).

### 5.4 Veto response payload

```json
{
  "command": "arm | takeoff | land | set_velocity | set_altitude | ...",
  "vetoed_by": ["sc_battery_min"],
  "timestamp": 1234567890,
  "current_state": "ARMED",
  "system_snapshot": {
    "battery_level": 15,
    "altitude": 0,
    "watchdogs": {"wd_imu_stream": "ARMED", "wd_ros2_heartbeat": "ARMED"}
  }
}
```

---

## 6. Interface with other modules

| Event | Emitter | Consumer | Payload |
|---|---|---|---|
| `watchdog_fired(name)` | Safety Monitor | Failure Detection | `{ name, source, timeout_ms, fired_at }` |
| `watchdog_cleared(name)` | Safety Monitor | Failure Detection, Diagnostics | `{ name, cleared_at }` |
| `veto(command, conditions)` | Safety Monitor | Orchestrator, Diagnostics | `VetoResponse` (see 5.4) |
| `condition_changed(name, enabled)` | Operator / Config | Safety Monitor | `{ name, enabled, changed_by }` |

---

## 7. Guards

| ID | Guard | Evaluated by | When |
|---|---|---|---|
| G200 | `veto_eval_time < 0.05 * cycle_time` | Safety Monitor | Every command evaluation |
| G210 | `sc_safety_veto == False` | Safety Monitor | Every command |
| G220 | `watchdog_registry[built_in].all { state in [ARMED, CLEARED] }` | Safety Monitor | At boot (startup validation) |

---

## 8. Failure injection

Safety Monitor exposes for simulation/demo mode:

```
inject_safety_condition(name: str) -> Result
  # Force a condition to BLOCK regardless of its scope.
  # This allows testing a FLIGHT-scoped condition even when the system is in IDLE.
  # The injection is cleared when the condition naturally returns to pass,
  # or via clear_injection(name).

simulate_heartbeat_loss(name: str) -> Result
  # Stop heartbeat reception for the named watchdog.
  # The watchdog will fire after timeout_ms.
```

Injection test requirements:
- Each built-in safety condition can be forced to BLOCK via `inject_safety_condition()`
- After injection, any command in the condition's scope is vetoed with the condition name
- Injection works independently of the condition's normal scope (enables testing from IDLE)
- Heartbeat loss simulation causes `watchdog_fired` within `timeout_ms`
- Clearing the injection restores normal condition evaluation

---

## 9. Observability

Safety Monitor exposes:

- `active_conditions` — list of safety conditions with current status (pass/fail)
- `veto_count` — total vetoes since last boot, by condition name
- `watchdog_states` — current state of every registered watchdog
- `last_veto` — most recent VetoResponse (see 5.4)
- `eval_time_p99` — 99th percentile veto evaluation latency

---

## 10. Data contracts

### VetoResponse

```json
{
  "command": "string",
  "vetoed_by": ["string"],
  "timestamp": "uint64 (monotonic)",
  "current_state": "StateId",
  "system_snapshot": {
    "battery_level": "float",
    "altitude": "float",
    "watchdogs": {"string": "WatchdogState"}
  }
}
```

### WatchdogConfig

| Field | Type | Required |
|-------|------|----------|
| `name` | string (unique) | Yes |
| `source` | enum (SENSOR, COMMS, SOFTWARE, EXTERNAL) | Yes |
| `timeout_ms` | uint64 > 0 | Yes |
| `auto_arm` | boolean | No (default: true) |
| `failure_class` | enum (DEGRADED, CRITICAL, TERMINAL) | Yes |
| `cooldown_ms` | uint64 ≥ 0 | No (default: 0) |
| `auto_clear` | boolean | No (default: false) |

### WatchdogState

```
enum WatchdogState { UNREGISTERED, REGISTERED, ARMED, FIRED, CLEARED }
```

### SafetyCondition

```json
{
  "name": "string (unique)",
  "condition": "expression",
  "scope": "enum (ALL, FLIGHT, ARM_ONLY)",
  "severity": "enum (WARN, BLOCK)",
  "enabled": "boolean"
}
```

### ConditionResult

```json
{
  "passed": "boolean",
  "condition_name": "string",
  "severity": "enum (WARN, BLOCK)",
  "details": "string | null"
}
```

---

## 11. Open questions

- Should `sc_safety_veto` appear in the configurable conditions table or
  remain a hard-coded invariant? Current design says hard-coded — it cannot
  be disabled by config.
- The 5% cycle time constraint is provisional. Must be validated on target
  hardware (Jetson or x86 with ROS 2 overhead).
- No independent watchdog monitors Safety Monitor itself. For the demo,
  this is accepted. For production, a hardware supervisor would be required.

---

## 11. Definition of Done

- [ ] Watchdog lifecycle implemented (REGISTERED, ARMED, FIRED, CLEARED)
- [ ] Heartbeat monitoring implemented for COMMS watchdogs
- [ ] `auto_clear` parameter implemented for COMMS watchdog auto-recovery
- [ ] All built-in safety conditions registered at boot
- [ ] Veto evaluation implemented (BLOCK rejects, WARN allows)
- [ ] VTO-1 through VTO-6 tested
- [ ] `sc_safety_veto` is always evaluated, cannot be disabled
- [ ] `sc_safety_veto` accepts both GPIO input and ROS 2 topic
- [ ] Veto evaluation timeout defaults to WARN (allow), except land/emergency_land
- [ ] Adapter condition registration: WARN-only by default, name uniqueness enforced
- [ ] Failure injection test for each built-in condition and watchdog
- [ ] Known limitation (no defense in depth) documented in dashboard or README
- [ ] Observability data verified (active_conditions, veto_count, watchdog_states)
- [ ] Open questions resolved and documented
