---
ID: DOC-SPEC-006
Revision: 1.0
Status: Draft
Author: Rémi Boivin
Approved by: (pending architectural review)
Last modified: 2026-05-26
---

# Policy Engine — NLSpec

Status: Draft
Owner: Platform
Last Updated: 2026-05-26
Related ADRs: ADR-004 (Safety > Policy — priorité des règles; Policy ne peut pas désactiver Safety)

---

## 1. Overview

### 1.1 Purpose
This spec describes the **Policy Engine** — the module that defines, stores,
and evaluates **configurable business rules**. Policy rules constrain the
drone's behavior in mission-specific ways (speed limits, altitude ceilings,
no-fly zones, battery thresholds). Unlike Safety conditions, Policy rules
are **operator-configurable** at runtime and can be created, modified, or
deleted without code changes.

It does NOT cover:
- Safety conditions (built-in, non-configurable — see Safety Monitor NLSpec)
- Safety veto logic (see Safety Monitor NLSpec)
- Watchdog timer management (see Safety Monitor NLSpec)
- Mission state machine transitions (see Mission State Machine NLSpec)
- Health indicator computation (see Diagnostics Engine NLSpec)
- Failure detection or confirmation (see Failure Detection NLSpec)

### 1.2 Goals
- Policy rules are evaluable on state transitions or mission events
- Rules can be added, modified, or removed at runtime without restart
- Every rule evaluation is observable and traceable
- Policy never overrides Safety — Safety veto is always final

### 1.3 Non-Goals
- Replace Safety conditions (Safety is built-in and non-suppressible)
- Enforce hard real-time constraints (Policy evaluation is best-effort within cycle budget)
- Automatically generate rules from telemetry (rules are operator-defined)
- Guarantee mission success via Policy (Policy constrains, it does not command)

---

## 2. Policy rule model

### 2.1 Rule schema

> **Req ID: PE-01** — Règle Policy avec nom, condition, sévérité, scope. Champs obligatoires validés à la création.

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `name` | string (unique) | Yes | — | Human-readable identifier |
| `description` | string | No | "" | Purpose of the rule |
| `condition` | expression | Yes | — | Boolean expression evaluated against system state |
| `scope` | enum (ALL, FLIGHT, ARM_ONLY, TRANSITION) | Yes | TRANSITION | When the rule is evaluated |
| `severity` | enum (WARN, BLOCK) | Yes | WARN | Consequence when condition fails |
| `enabled` | boolean | No | true | Whether the rule is active |
| `params` | dict | No | {} | Rule-specific parameters (thresholds, polygon vertices, etc.) |
| `tags` | list[string] | No | [] | Operator-defined labels for grouping |

### 2.2 Severity constraints

Per ADR-004:

| Severity | Effect | Can override Safety? |
|----------|--------|---------------------|
| WARN | Command allowed, warning logged and emitted as event | No |
| BLOCK | Command rejected with violation report | No — Safety BLOCK is evaluated first and is final |

A Policy BLOCK is weaker than a Safety BLOCK in one way: it can be **overridden**
by an operator with appropriate privileges (expert mode). A Safety BLOCK can
never be overridden.

> **Req ID: PE-02** — BLOCK Policy contournable. Opérateur expert peut outrepasser une règle BLOCK.

### 2.3 Scope

| Scope | Evaluated when | Examples |
|-------|---------------|----------|
| ALL | Every command and every transition | Battery minimum for return-home |
| FLIGHT | Only during S3 TAKEOFF, S4 NAVIGATING, S5 LANDING | Altitude ceiling, speed limit |
| ARM_ONLY | Only during S1→S2 transition | Minimum battery for arm |
| TRANSITION | Only during explicit state transitions (see §4) | Geofence check on S3→S4 |

---

## 3. Built-in policy rules

These rules are registered at boot and can be modified or disabled by the
operator (unlike Safety conditions which are immutable).

> **Req ID: PE-03** — Règles built-in enregistrées au boot. 5 règles préconfigurées.

| Name | Condition | Scope | Severity | Default | Params |
|------|-----------|-------|----------|---------|--------|
| `pc_altitude_ceiling` | `altitude < params.max_altitude` | FLIGHT | WARN | enabled | `max_altitude: 50.0` |
| `pc_speed_limit` | `linear_velocity < params.max_linear AND angular_velocity < params.max_angular` | FLIGHT | WARN | enabled | `max_linear: 5.0, max_angular: 1.5` |
| `pc_geofence_soft` | `position inside params.geofence_polygon` | FLIGHT | WARN | enabled | `geofence_polygon: [...]` |
| `pc_battery_return_home` | `battery_level > params.min_battery` | ALL | WARN | enabled | `min_battery: 20.0` |
| `pc_no_fly_zone` | `position not inside params.restricted_zones` | FLIGHT | BLOCK | disabled | `restricted_zones: [...]` |

### 3.1 Difference from Safety conditions

Compare with Safety Monitor NLSpec §4.2:

| Aspect | Safety (`sc_*`) | Policy (`pc_*`) |
|--------|-----------------|------------------|
| Configurable | Threshold only | Full rule (condition, severity, scope) |
| Default severity | BLOCK | WARN |
| Operator override | Never | Possible (expert mode) |
| Built-in count | 5 | 5 |
| Evaluation trigger | Every command | State transition or event |
| Hardware GPIO | `sc_safety_veto` uses GPIO | No hardware dependency |

---

## 4. Evaluation

### 4.1 Evaluation flow

Policy rules are evaluated **after** Safety conditions have passed.

```
Command or transition trigger received
  → Safety Monitor evaluates Safety conditions (§5 Safety Monitor NLSpec)
  → If Safety BLOCK: command vetoed, Policy is NOT evaluated
  → If Safety ALLOW: Policy Engine evaluates matching Policy rules
    → If any Policy BLOCK and no operator override: command rejected
    → If any Policy WARN: command allowed, warnings emitted
    → If all Policy pass: command proceeds to adapter
```

> **Req ID: PE-04** — Safety évalué avant Policy. Si Safety BLOCK, Policy pas évalué.

### 4.2 Evaluation triggers

| Trigger | Policy scope | When |
|---------|-------------|------|
| `arm()` command | ARM_ONLY, ALL | Before arm is sent to adapter |
| `takeoff()` command | ARM_ONLY, FLIGHT, ALL | Before takeoff is sent to adapter |
| State transition (S3→S4) | TRANSITION, FLIGHT, ALL | During transition execution |
| State transition (S4→S5) | TRANSITION, FLIGHT, ALL | During transition execution |
| Mission objective change | TRANSITION, ALL | When new objective is activated |

### 4.3 Evaluation rules

- [POL-1] Policy rules are evaluated in registry order (built-in first, then operator-added).
  First BLOCK match wins — subsequent rules are not evaluated.
- [POL-2] A BLOCK rule can be overridden by an operator with `override_policy_rule(name, reason, duration_ms)`.
  The override is logged and expires after `duration_ms`. After expiry, the rule returns to normal evaluation.
- [POL-3] A WARN rule never blocks a command — it always allows execution with a warning event.
- [POL-4] If a rule's condition references a non-existent health indicator, the rule is skipped
  (logged at WARN level) and evaluation continues to the next rule.
- [POL-5] If ALL rules are skipped (no match), the command is allowed.

> **Req ID: PE-05** — BLOCK Policy peut être outpassé. override_policy_rule() avec durée limitée.

---

## 5. Policy registry

### 5.1 Rule lifecycle

```
CREATED → ENABLED → DISABLED → ENABLED
          ENABLED → MODIFIED → ENABLED
          ENABLED → DELETED
```

| Transition | Trigger | Validation |
|------------|---------|------------|
| CREATED | `create_rule(rule_schema)` | Name uniqueness, expression validation, scope valid |
| ENABLED → DISABLED | `disable_rule(name)` | Rule must exist |
| DISABLED → ENABLED | `enable_rule(name)` | Rule must exist |
| ENABLED → MODIFIED | `update_rule(name, updates)` | Same validation as CREATED |
| * → DELETED | `delete_rule(name)` | Rule must not be built-in (built-in rules are deletable but re-register on next boot) |

> **Req ID: PE-06** — CRUD règles Policy. create/read/update/disable/delete disponibles.

### 5.2 Registry structure

```
PolicyRegistry:
  - built_in: list[PolicyRule]  # Loaded at boot from default config
  - operator: list[PolicyRule]  # Created at runtime by operator
  - by_name: dict[str, PolicyRule]  # Fast lookup
  - overrides: dict[str, OverrideEntry]  # Active operator overrides
```

### 5.3 Persistence

Operator-created rules are persisted to a YAML file (`config/policy/rules.yaml`).

Persistence timing:
- **On create** (`create_rule`): Written to YAML immediately (synchronous write). If the write fails, the rule is created in memory but the error is returned to the caller. The system continues with the in-memory rule.
- **On update** (`update_rule`): Written to YAML immediately. On write failure, the update is still applied in memory (latest wins).
- **On delete** (`delete_rule`): Removed from YAML immediately. On write failure, the rule is removed from memory and the file is marked dirty (logged).
- **On disable/enable** (`disable_rule`, `enable_rule`): Written to YAML immediately (the `enabled` field changes).
- **On shutdown** (graceful): A final sync writes all in-memory state to YAML. If the process crashes between two operations, the last successful YAML write is restored on next boot — at most one operation may be lost.

Rules are reloaded from `config/policy/rules.yaml` on system boot. If the file is missing or malformed, only built-in rules are loaded and a warning is logged.

Built-in rules are defined in `config/policy/default.yaml` and cannot be
deleted permanently (they re-register on boot). Operator modifications to
built-in rules are persisted and reapplied after boot.

> **Req ID: PE-07** — Règles persisted. Fichier YAML rechargé au boot.

---

## 6. Override mechanism

### 6.1 Operator override

An authorized operator can temporarily override a BLOCK policy rule:

```
override_policy_rule(name: str, reason: str, duration_ms: uint64) -> Result
```

| Parameter | Description |
|-----------|-------------|
| `name` | Rule to override |
| `reason` | Mandatory reason (logged for audit) |
| `duration_ms` | How long the override remains active (max: 300000 = 5 min) |

### 6.2 Override behavior

- While an override is active, the rule is skipped during evaluation
- After `duration_ms` expires, the rule returns to normal evaluation
- An override can be cancelled early via `cancel_override(name)`
- Overrides are logged with operator identity, rule name, reason, and timestamp
- At most **3 concurrent overrides** are allowed. This limit matches the expected number of simultaneously active emergency situations in a single-mission context (e.g., no-fly zone override + speed limit override + altitude ceiling override). Exceeding this limit is rejected. The limit is configurable via `config/policy/default.yaml` (`max_concurrent_overrides`).

### 6.3 Audit trail

Every override is recorded:

```json
{
  "rule_name": "pc_no_fly_zone",
  "overridden_by": "operator_identity",
  "reason": "Emergency medical delivery to restricted zone",
  "created_at": 1234567890,
  "expires_at": 1234568190,
  "cancelled_at": null
}
```

---

## 7. Interface with other modules

| Event / Call | Emitter | Consumer | Payload |
|---|---|---|---|
| `policy_violation(rule, command, state)` | Policy Engine | Orchestrator | `PolicyViolation` (§8) |
| `policy_warning(rule, command, state)` | Policy Engine | Diagnostics (observability) | `PolicyViolation` (severity: WARN) |
| `policy_override_active(name, reason, expires_at)` | Policy Engine | Diagnostics | Override metadata |
| `evaluate_policy(trigger, context)` | Orchestrator | Policy Engine | List of matching `PolicyViolation` or empty |
| `create_rule(schema)` | Operator / Config | Policy Engine | Result OK or error |
| `update_rule(name, updates)` | Operator / Config | Policy Engine | Result OK or error |
| `delete_rule(name)` | Operator / Config | Policy Engine | Result OK or error |
| `override_policy_rule(name, reason, duration_ms)` | Operator | Policy Engine | Result OK or error |

---

## 8. Guards

| ID | Guard | Evaluated by | When |
|----|-------|-------------|------|
| G500 | `no_active_policy_override_for(name)` | Policy Engine | Before evaluating a rule with active override |
| G510 | `operator_authorized_for_override` | Orchestrator | Before accepting override_policy_rule() call |
| G520 | `concurrent_overrides < 3` | Policy Engine | Before creating a new override |

---

## 9. Data contracts

### PolicyRule

```json
{
  "name": "string (unique)",
  "description": "string",
  "condition": "expression",
  "scope": "enum (ALL, FLIGHT, ARM_ONLY, TRANSITION)",
  "severity": "enum (WARN, BLOCK)",
  "enabled": "boolean",
  "params": "dict",
  "tags": ["string"],
  "created_at": "uint64 | null",
  "updated_at": "uint64 | null"
}
```

### PolicyViolation

```json
{
  "rule_name": "string",
  "severity": "enum (WARN, BLOCK)",
  "trigger": "string",
  "state_at_violation": "StateId",
  "condition_expression": "string",
  "evaluated_values": {
    "param_name": "current_value"
  },
  "overridden": "boolean",
  "overridden_by": "string | null",
  "timestamp": "uint64 (monotonic)"
}
```

### OverrideEntry

```json
{
  "rule_name": "string",
  "overridden_by": "string",
  "reason": "string",
  "created_at": "uint64 (monotonic)",
  "expires_at": "uint64 (monotonic)",
  "cancelled_at": "uint64 | null"
}
```

### PolicyRegistry

```json
{
  "built_in_count": "uint8",
  "operator_count": "uint8",
  "active_overrides": "uint8",
  "total_rules": "uint8"
}
```

---

## 10. Failure injection

The Policy Engine exposes for simulation/demo mode:

```
inject_policy_violation(rule_name: str) -> Result
  # Force the named rule to evaluate as failed (condition = false).
  # The rule returns to normal evaluation after N cycles (default 5).

override_injection(rule_name: str, duration_ms: uint64) -> Result
  # Simulate an operator override for the given rule.
  # The override expires after duration_ms.

simulate_all_rules_pass() -> Result
  # Force ALL policy rules to evaluate as passed for the next cycle.
  # Useful for isolating Safety vs Policy behavior in tests.
```

Injection test requirements:
- Each built-in policy rule can be forced to fail via `inject_policy_violation()`
- Operator override simulation correctly skips the rule during evaluation
- Override expiry restores normal evaluation automatically
- `simulate_all_rules_pass()` allows testing that Safety still works when Policy is bypassed
- Injection is only available in simulation/demo mode

> **Req ID: PE-08** — Injection violation Policy. inject_policy_violation() disponible en mode démo.

---

## 11. Observability

The Policy Engine exposes:

- `active_rules` — count of enabled rules (built-in + operator)
- `violations` — total policy violations since boot, by rule name
- `overrides` — currently active operator overrides
- `last_violation` — most recent PolicyViolation entry
- `rule_registry` — all registered rules with their status (enabled/disabled/overridden)

---

## 12. Open questions

- Should `pc_geofence_soft` and Safety `sc_geofence` share the same polygon definition
  or have independent configurations? Current design: independent — Safety geofence is
  a hard limit, Policy geofence is a soft warning.
- What is the exact format for operator identity in override audit trail? Current design:
  string — can be a username, API key ID, or session token depending on deployment.
- Persistence: YAML is chosen for simplicity. Should a future version support a database
  backend (SQLite, PostgreSQL) for multi-operator environments? Not in scope for demo.
- `pc_no_fly_zone` is BLOCK by default but disabled — should it be enabled by default?
  Current design: disabled to avoid blocking demo scenarios. Operator enables it explicitly.

---

## 13. Definition of Done

- [ ] All 5 built-in policy rules registered at boot from `config/policy/default.yaml`
- [ ] Policy rule schema validated on create/update (name uniqueness, expression validity)
- [ ] Evaluation flow: Safety → Policy (if Safety BLOCK, Policy not evaluated)
- [ ] POL-1 through POL-5 tested
- [ ] WARN severity allows command, BLOCK severity rejects command
- [ ] Operator override mechanism implemented: override, expiry, cancel
- [ ] Override audit trail logged (operator, rule, reason, timestamp)
- [ ] Max concurrent overrides enforced (default 3, configurable via `max_concurrent_overrides`)
- [ ] Built-in rules re-register on boot; operator rules persisted to YAML (immediate on CRUD, final sync on shutdown)
- [ ] CRUD API: create, read, update, disable, enable, delete
- [ ] Failure injection for each built-in rule
- [ ] Override injection and expiry tested
- [ ] `simulate_all_rules_pass()` tested with Safety still active
- [ ] Observability data verified (active_rules, violations, overrides)
- [ ] Open questions resolved and documented
