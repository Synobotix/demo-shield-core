---
ID: DOC-ARCH-010
Revision: 1.0
Status: Draft
Author: Rémi Boivin
Approved by: (pending NLSpec approval)
Last modified: 2026-05-26
---

# NLSpec → Test Traceability Matrix

## Objective

This matrix links each NLSpec requirement to its corresponding GoogleTest test cases.
It serves as the validation plan (§6 ISO 10013).

## Convention

| Column | Meaning |
|---------|---------------|
| **ID** | Unique requirement identifier |
| **NLSpec** | Normative source |
| **Requirement** | Expected behavior |
| **Test** | Target test file |
| **Acceptance criterion** | Measurable success condition |

## Safety Monitor

| ID | NLSpec | Requirement | Test | Criterion |
|----|--------|----------|------|---------|
| SF-01 | safety-monitor | Watchdog timeout → veto | `safety_monitor_test.cpp` | Veto issued within the allotted time |
| SF-02 | safety-monitor | Max altitude → BLOCK | `safety_condition_test.cpp` | Command rejected if altitude > threshold |
| SF-03 | safety-monitor | Min battery → BLOCK | `safety_condition_test.cpp` | Command rejected if battery < threshold |
| SF-04 | safety-monitor | Safety evaluated on every command | `safety_monitor_test.cpp` | 100% of commands go through evaluate() |
| SF-05 | safety-monitor | Safety timeout bounded | `safety_monitor_test.cpp` | Evaluation time ≤ 5% of cycle time (provisional — to be validated on target) |

## Failure Detection

| ID | NLSpec | Requirement | Test | Criterion |
|----|--------|----------|------|---------|
| FD-01 | failure-detection | Anomaly detection | `failure_detector_test.cpp` | Abnormal signal detected in < 3 cycles |
| FD-02 | failure-detection | Confirmation: ANOMALY → DEGRADED → CONFIRMED | `failure_detector_test.cpp` | Correct transition through 3 states |
| FD-03 | failure-detection | False positive rejected | `failure_detector_test.cpp` | Normal signal → no CONFIRMED |
| FD-04 | failure-detection | FailureEmitted event on CONFIRMED | `failure_detector_test.cpp` | EventBus receives FailureEmitted |

## Mission State Machine

| ID | NLSpec | Requirement | Test | Criterion |
|----|--------|----------|------|---------|
| MSM-01 | mission-state-machine | 12 states defined | `mission_state_machine_test.cpp` | All states accessible |
| MSM-02 | mission-state-machine | Valid transitions | `mission_state_machine_test.cpp` | NAVIGATING → LANDING OK |
| MSM-03 | mission-state-machine | Invalid transitions blocked | `mission_state_machine_test.cpp` | NAVIGATING → ARMED → error |
| MSM-04 | mission-state-machine | S7 FAILED → S8 DETECTED mandatory | `mission_state_machine_test.cpp` | No direct FAILED → NAVIGATING |
| MSM-05 | mission-state-machine | Transition timestamped and traced | `mission_state_machine_test.cpp` | Timestamp present in log |

## Recovery Strategy

| ID | NLSpec | Requirement | Test | Criterion |
|----|--------|----------|------|---------|
| RS-01 | recovery-strategy | Recovery selected according to type | `recovery_strategy_test.cpp` | Correct strategy for each type |
| RS-02 | recovery-strategy | Recovery plan executed step by step | `recovery_strategy_test.cpp` | Success/failure per step |
| RS-03 | recovery-strategy | One recovery → single queue | `recovery_strategy_test.cpp` | New recovery blocked if one is in progress |
| RS-04 | recovery-strategy | Recovery failure → ESCALATED | `recovery_strategy_test.cpp` | Transition RECOVERING → ESCALATED |

## Diagnostics Engine

| ID | NLSpec | Requirement | Test | Criterion |
|----|--------|----------|------|---------|
| DE-01 | diagnostics-engine | IMU health tracked | `diagnostics_engine_test.cpp` | imu_health updated each cycle |
| DE-02 | diagnostics-engine | Altitude confidence metric | `diagnostics_engine_test.cpp` | altitude_consistency computed each cycle |
| DE-03 | diagnostics-engine | Diagnostic guards (G20/G30/G40/G70) | `diagnostics_engine_test.cpp` | Data provided for each guard |
| DE-04 | diagnostics-engine | Fresh data guaranteed | `diagnostics_engine_test.cpp` | Stale indicator → guard fails |
| DE-05 | diagnostics-engine | Degraded SLAM confidence → warning | `diagnostics_engine_test.cpp` | localisation < 0.6 logged |
| DE-06 | diagnostics-engine | Last valid GPS position preserved | `diagnostics_engine_test.cpp` | last_known_good_position available for recovery |
| DE-07 | diagnostics-engine | S9 diagnostic | `diagnostics_engine_test.cpp` | Report produced with snapshot + candidate strategies |
| DE-08 | diagnostics-engine | SLAM degradation injection | `diagnostics_engine_test.cpp` | simulate_slam_degradation() available in demo mode |

## Policy Engine

| ID | NLSpec | Requirement | Test | Criterion |
|----|--------|----------|------|---------|
| PE-01 | policy-engine | Policy rule with name, condition, severity, scope | `policy_engine_test.cpp` | Required fields validated on creation |
| PE-02 | policy-engine | BLOCK Policy overrideable | `policy_engine_test.cpp` | Expert operator can override a BLOCK rule |
| PE-03 | policy-engine | Built-in rules registered at boot | `policy_engine_test.cpp` | 5 preconfigured rules |
| PE-04 | policy-engine | Safety evaluated before Policy | `policy_engine_test.cpp` | If Safety BLOCK, Policy is not evaluated |
| PE-05 | policy-engine | BLOCK Policy can be overridden | `policy_engine_test.cpp` | override_policy_rule() with limited duration |
| PE-06 | policy-engine | CRUD Policy rules | `policy_engine_test.cpp` | create/read/update/disable/delete available |
| PE-07 | policy-engine | Rules persisted | `policy_engine_test.cpp` | YAML file reloaded at boot |
| PE-08 | policy-engine | Policy violation injection | `policy_engine_test.cpp` | inject_policy_violation() available in demo mode |

## Coverage

| NLSpec | Requirements | Planned tests | Target coverage |
|--------|-----------|-----------------|------------------|
| Safety Monitor | 5 | 5 | 100% |
| Failure Detection | 4 | 4 | 100% |
| Mission State Machine | 5 | 5 | 100% |
| Recovery Strategy | 4 | 4 | 100% |
| Diagnostics Engine | 8 | 8 | 100% |
| Policy Engine | 8 | 8 | 100% |

Tests will be implemented during the coding phase. This matrix will be updated as work progresses.
