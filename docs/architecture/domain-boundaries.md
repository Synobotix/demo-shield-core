---
ID: DOC-ARCH-003
Revision: 1.0
Status: Approuvé
Author: Rémi Boivin
Approved by: Rémi Boivin (Architect)
Last modified: 2026-05-26
---

# Business Domains

Shield Core is organized into **bounded contexts**.
Each context encapsulates a coherent set of responsibilities,
with its own entities, invariants, and ubiquitous language.

## Overview

```mermaid
graph TB
    subgraph BoundedContexts["Contextes métier bornés"]
        M[MISSION<br/>Cycle de vie : planification → exécution → terminaison]
        S[SAFETY<br/>Watchdogs, garde-fous, conditions de sécurité]
        R[RECOVERY<br/>Détection → diagnostic → reprise → retour nominal]
        D[DIAGNOSTICS<br/>État de santé, métriques, seuils, dégradation]
        P[POLICY<br/>Règles : armement, vitesse, zones interdites]
        MET[METRICS<br/>Collecte, agrégation, exposition runtime]
    end
```

## Context: MISSION

### Responsibility
Manage the complete lifecycle of an autonomous mission.

### Entities
- `Mission`: global state, objective, termination condition
- `MissionState`: state machine (BOOT, IDLE, ARMED, TAKEOFF, NAVIGATING, LANDING, COMPLETED, FAILED, DETECTED, DIAGNOSING, RECOVERING, ESCALATED)
- `Waypoint`: intermediate position in a mission
- `Objective`: mission objective (exploration, inspection, tracking)

### Invariants
- A mission in the NAVIGATING state cannot receive an arming command
- The FAILED → recovery transition must always go through RECOVERY (DETECTED → DIAGNOSING → RECOVERING)
- Every state transition is timestamped and traced
- Forbidden transitions (e.g., NAVIGATING → ARMED, LANDING → NAVIGATING) are verified at init

## Context: SAFETY

### Responsibility
Prevent the system from entering a dangerous state, regardless of the state of other contexts.

### Entities
- `SafetyMonitor`: continuously evaluates safety conditions
- `Watchdog`: guard timer with trigger
- `SafetyCondition`: safety rule (e.g., max altitude, max speed, min battery)
- `SafetyVeto`: cancellation of a command because it violates a condition

### Invariants
- Safety has the **final word** on every command — no other context can override a veto
- Safety never blocks the main loop (guaranteed max timeout)
- Every violation is logged and traced immediately

## Context: RECOVERY

### Responsibility
Detect an abnormal situation, diagnose the cause, choose a recovery strategy, and return the system to a nominal state.

### Entities
- `FailureDetector`: evaluates incoming signals, applies confirmation (ANOMALY → DEGRADED → CONFIRMED), decides if a failure is confirmed
- `RecoveryStrategy`: sequence of actions for recovery (e.g., emergency landing, SLAM recalibration, sensor restart)
- `RecoveryPlan`: step-by-step, with success/failure conditions for each step
- `RecoveryState`: recovery follows the mission state machine states (DETECTED → DIAGNOSING → RECOVERING → return to NAVIGATING or ESCALATED → LANDING)

### Invariants
- One recovery cannot interrupt another (recovery queue)
- If recovery fails → ESCALATED (safe stop)
- Every recovery is replayable: inputs/outputs are recorded

## Context: DIAGNOSTICS

### Responsibility
Produce a real-time assessment of system health.

### Entities
- `DiagnosticReport`: overall health state with severity level
- `HealthIndicator`: interpreted metric (e.g., SLAM confidence, loop latency, IMU drift)
- `DiagnosticRule`: thresholds and conditions that transform a metric into a diagnosis
- `Alert`: alert triggered when an indicator passes a threshold

### Invariants
- Diagnostics is read-only on other contexts — it can only read, never command
- Alerts are classified by severity (DEBUG, INFO, WARN, ERROR, CRITICAL)
- Diagnostics must survive a recovery (diagnosis is not reset by a recovery)

## Context: POLICY

### Responsibility
Define and evaluate business rules that constrain drone behavior.

### Entities
- `PolicyRule`: parameterizable business rule
- `PolicyEngine`: rule evaluation engine
- `PolicyViolation`: recorded violation with details

### Boundary with Safety

Policy and Safety both operate on rules (altitude, speed, battery). The distinction:

| Criterion | Safety (built-in) | Policy (configurable) |
|---|---|---|
| **Severity** | BLOCK — definitive veto | WARN or BLOCK depending on the rule |
| **Configurable** | No (built-in, except thresholds) | Yes (creation, modification, deletion) |
| **Evaluation** | On every command, before execution | On state transition or event |
| **Overridable** | No (except G10 exception, see MSM NLSpec) | Yes by the operator |

Safety conditions take priority: if a Safety BLOCK and a Policy WARN conflict, the Safety veto wins. Policy cannot disable a Safety condition.

### Rule examples
- Maximum altitude: 50 m in navigation mode
- Maximum speed: 5 m/s indoors, 10 m/s outdoors
- No-fly zone: operator-defined polygon
- Minimum battery: 20% → automatic return

## Context: METRICS

### Responsibility
Collect, aggregate, store, and expose runtime metrics for observability.

### Entities
- `MetricPoint`: a timestamped metric point with tags
- `MetricSeries`: time series
- `MetricAggregator`: aggregation (average, percentile, min, max)

### Key metrics
- Control loop latency
- SLAM localization confidence
- Failure detection time
- Recovery duration
- Controller stability (oscillation, overshoot)

---

## Change History

| Rev | Date | Author | Description |
|-----|------|--------|-------------|
| 1.0 | 2026-05-26 | Rémi Boivin | Initial creation |
