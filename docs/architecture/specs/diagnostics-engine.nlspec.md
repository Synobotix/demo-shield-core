---
ID: DOC-SPEC-005
Revision: 1.0
Status: Draft
Author: Rémi Boivin
Approved by: (pending architectural review)
Last modified: 2026-05-26
---

# Diagnostics Engine — NLSpec

Status: Draft
Owner: Platform
Last Updated: 2026-05-26
Related ADRs: ADR-003 (Event Bus SPOF — the Diagnostics Engine depends on Event Bus for inter-module communication; a bus failure means diagnostics data is also lost)

---

## 1. Overview

### 1.1 Purpose
This spec describes the **Diagnostics Engine** — the module that computes,
maintains, and exposes **health indicators** for all subsystems. It is the
central source of truth for system health, consumed by guards (MSM),
watchdog thresholds (Failure Detection), diagnosis (Recovery Manager),
and safety conditions (Safety Monitor).

It does NOT cover:
- Watchdog timer management (see Safety Monitor NLSpec)
- Failure confirmation levels (see Failure Detection NLSpec)
- Recovery strategy selection (see Recovery Strategy NLSpec)
- State machine transition logic (see Mission State Machine NLSpec)
- Safety veto evaluation (see Safety Monitor NLSpec)

### 1.2 Goals
- Every health indicator is computable without blocking the main loop
- Health indicators are updated at a bounded frequency (≤ 1 per cycle)
- Any module can query any health indicator by name
- Diagnostics data is observable in real time and frozen at failure time

### 1.3 Non-Goals
- Predict future health degradation (prognostics)
- Store long-term health history (a future DiagnosticsPort adapter could)
- Distinguish between sensor failure and true environment change
- Run diagnosis on hardware-in-the-loop (simulation-only)

---

## 2. Health indicators

### 2.1 Indicator model

Each health indicator is a named, typed value with metadata.

| Field | Type | Description |
|-------|------|-------------|
| `name` | string (unique) | Identifier for the indicator |
| `value` | float or enum | Current value (normalized 0.0–1.0 for floats) |
| `confidence` | float [0.0, 1.0] | Confidence in the current value |
| `last_updated` | timestamp | Monotonic time of last update |
| `stale_threshold_ms` | integer | Max age before the indicator is considered stale |
| `source` | enum (SENSOR, COMPUTED, EXTERNAL) | Origin of the indicator |

### 2.2 Built-in indicators

These indicators are registered at boot and updated each cycle.

> **Req ID: DE-01** — Santé IMU suivie. imu_health mis à jour chaque cycle.

| Name | Type | Source | Update | Stale threshold | Description |
|------|------|--------|--------|-----------------|-------------|
| `imu_health` | float [0,1] | SENSOR | Every cycle | 1000 ms | Gyro bias + accelerometer variance → normalized score |
| `gps_fix_quality` | enum (0=NO_FIX, 1=2D, 2=3D, 3=DGPS, 4=RTK_FIXED) | SENSOR | Every cycle | 2000 ms | GPS fix quality from receiver |
| `gps_satellites` | integer | SENSOR | Every cycle | 2000 ms | Number of visible satellites |
| `gps_hdop` | float | SENSOR | Every cycle | 2000 ms | Horizontal dilution of precision |
| `battery_level` | float [0,100] | SENSOR | Every cycle | 1000 ms | Battery percentage |
| `battery_voltage` | float | SENSOR | Every cycle | 1000 ms | Battery voltage (V) |
| `battery_temperature` | float | SENSOR | Every 10 cycles | 5000 ms | Battery temperature (°C) |
| `localization_confidence` | float [0,1] | COMPUTED | Every cycle | 1000 ms | SLAM/camera-based localization quality |
| `altitude_consistency` | float [0,1] | COMPUTED | Every cycle | 1000 ms | Barometer vs visual altitude agreement |
| `velocity_health` | float [0,1] | COMPUTED | Every cycle | 1000 ms | Optical flow + IMU fusion quality |
| `safety_veto_gpio` | bool | EXTERNAL | On change | — | Hardware GPIO safety stop state |
| `safety_veto_topic` | bool | EXTERNAL | On change | — | ROS 2 /safety_stop topic state |

### 2.3 Indicator computation

#### `imu_health`
Computed from gyro bias stability and accelerometer variance over a sliding window of 10 samples.

```text
gyro_bias_deviation = std(gyro_bias_window) / max_expected_bias
accel_variance = var(accel_samples) / max_expected_variance
imu_health = 1.0 - clamp((gyro_bias_deviation + accel_variance) / 2.0, 0.0, 1.0)
```

#### `localization_confidence`
Provided by the SLAM system via DiagnosticsPort. Falls back to 0.0 if stale.

```text
localization_confidence = clamp(raw_slam_confidence, 0.0, 1.0)
if age_ms > stale_threshold_ms: localization_confidence = 0.0
```

#### `altitude_consistency`
Compares barometric altitude with visual/ultrasonic altitude estimate.

```text
altitude_error = abs(baro_altitude - visual_altitude)
altitude_consistency = 1.0 - clamp(altitude_error / max_allowed_error, 0.0, 1.0)
```

> **Req ID: DE-02** — Métrique de confiance altitude. altitude_consistency calculée chaque cycle.

### 2.4 DiagnosticsPort — data input interface

The Diagnostics Engine receives raw data through the `DiagnosticsPort` interface.
All adapters (ROS 2, PX4, simulation) implement this port.

```
interface DiagnosticsPort:
    get_imu_raw() -> IMURaw { gyro: Vec3, accel: Vec3, timestamp: uint64 }
    get_gps_raw() -> GPSRaw { lat: double, lon: double, hdop: float, satellites: uint8, fix_quality: uint8 }
    get_battery_raw() -> BatteryRaw { voltage: float, current: float, temperature: float }
    get_slam_confidence() -> float [0.0, 1.0] | None
    get_baro_altitude() -> float
    get_visual_altitude() -> float | None
    get_velocity_estimate() -> Velocity { linear: Vec3, angular: Vec3 }
    get_safety_gpio_state() -> bool
```

Rules:
- Each `get_*()` call must return within ≤ 1% of the main cycle time. If the call exceeds this bound, the port returns `None` and the indicator is marked stale.
- `get_slam_confidence()` may return `None` if SLAM is not available — the indicator defaults to 0.0.
- `get_visual_altitude()` may return `None` in low-light conditions — altitude_consistency falls back to 1.0 (trust baro only).
- The port is called once per cycle, in order of the indicator table (§2.2). If any call exceeds its time budget, remaining indicators use their last known value.

---

## 3. Guards consumed by MSM

The Diagnostics Engine provides the data that MSM guards evaluate.

> **Req ID: DE-03** — Gardes diagnostics (G20/G30/G40/G70). Données fournies pour chaque garde.

| Guard ID | Indicator | Condition | Evaluated at transitions |
|----------|-----------|-----------|--------------------------|
| G20 | `battery_level` | `battery_level > 20.0` | S1→S2, S2→S3 |
| G30 | `gps_fix_quality` | `gps_fix_quality >= 2` | S1→S2 |
| G40 | `imu_health` | `imu_health >= 0.3` and `imu_health.confidence > 0.5` | S1→S2 |
| G70 | `localization_confidence` | `localization_confidence >= 0.6` | S3→S4, S10→S4 |

Guard evaluation rules:
- If the indicator is stale (age > stale_threshold_ms), the guard fails with reason `stale_indicator`
- If the indicator has confidence < 0.2, the guard fails with reason `low_confidence`
- Guard results are cached for the duration of one cycle to avoid re-evaluation within the same tick

> **Req ID: DE-04** — Donnée fraîche garantie. Indicateur stale → garde échoue.

---

## 4. Thresholds consumed by Failure Detection

The Diagnostics Engine provides threshold data for the following watchdogs
(see Failure Detection NLSpec §4.3):

| Watchdog | Indicator monitored | Threshold | Effect |
|----------|-------------------|-----------|--------|
| `wd_battery_critical` | `battery_level` | `battery_level < 10.0` | Immediate CONFIRMED (EXTERNAL source) |
| `wd_geofence` | GPS position (computed from `gps_fix_quality` + waypoint list) | Position outside geofence polygon | Immediate CONFIRMED (EXTERNAL source) |
| `wd_slam_confidence` | `localization_confidence` | `localization_confidence < 0.3` for 3 consecutive cycles | Triggers SENSOR watchdog firing |

The Diagnostics Engine does NOT emit watchdog events directly. Instead:
- It updates the health indicator values each cycle
- The Safety Monitor reads these indicators and evaluates the threshold conditions
- If thresholds are breached, Safety Monitor handles the watchdog lifecycle

---

## 5. SLAM confidence monitoring

### 5.1 Behavior

SLAM confidence is monitored continuously. The Diagnostics Engine tracks:

| Parameter | Value | Notes |
|-----------|-------|-------|
| Evaluation frequency | Every cycle | Same as main loop |
| Healthy threshold | >= 0.6 | Matches G70 |
| Warning threshold | >= 0.3 and < 0.6 | Logged, observable |
| Critical threshold | < 0.3 | Triggers wd_slam_confidence |
| Consecutive cycles required | 3 | Before watchdog fires |

### 5.2 Stale handling

If `localization_confidence` has not been updated within `stale_threshold_ms`,
the Diagnostics Engine sets it to 0.0. This ensures stale SLAM data is treated
as lost localization.

> **Req ID: DE-05** — Confiance SLAM dégradée → warning. localisation < 0.6 loggué.

---

## 6. last_known_good_position

The Diagnostics Engine maintains a rolling `last_known_good_position` for
recovery use.

### 6.1 Definition

`last_known_good_position` is the most recent position estimate that
satisfies ALL of:

1. `gps_fix_quality >= 2` (3D fix or better)
2. `localization_confidence >= 0.6`
3. `altitude_consistency >= 0.5`

### 6.2 Update rule

Position is updated every cycle when all three conditions are met.
If any condition fails, position is NOT updated — the last good value is retained.

### 6.3 Consumer

The Recovery Manager's `land_immediately` strategy uses this as the landing
zone when GPS is the failed sensor (see Recovery Strategy NLSpec §10, Open Question).

> **Req ID: DE-06** — Dernière position GPS valide conservée. last_known_good_position dispo pour recovery.

---

## 7. Diagnosis mode (S9 DIAGNOSING)

When invoked during S9 DIAGNOSING (action A130), the Diagnostics Engine
produces a **diagnosis report**.

### 7.1 Report structure

```json
{
  "failure_report": { /* from Failure Detection */ },
  "health_snapshot": {
    "imu_health": 0.45,
    "gps_fix_quality": 2,
    "battery_level": 85.0,
    "localization_confidence": 0.92,
    "altitude_consistency": 0.88
  },
  "stale_indicators": [],
  "degraded_indicators": [
    {"name": "imu_health", "value": 0.45, "threshold": 0.3, "trend": "declining"}
  ],
  "candidate_strategies": ["recover_imu"],
  "diagnosis_timestamp": 1234567890
}
```

### 7.2 Strategy suggestion

The Diagnostics Engine suggests recovery strategies based on the diagnosis:

| Diagnostic finding | Suggested strategy |
|--------------------|-------------------|
| IMU degradation + no other fault | `recover_imu` |
| ROS 2 topics stale | `recover_comms_ros` |
| PX4 heartbeat missing | `recover_comms_px4` |
| Action timeout only | `recover_action` |
| SLAM confidence critically low | `recover_slam` (pending Diagnostics NLSpec, falls back to `recover_imu`) |
| Multiple simultaneous faults | `land_immediately` |

The Recovery Manager MAY override this suggestion based on its own selection
logic (SEL-1 through SEL-4 in Recovery Strategy NLSpec).

> **Req ID: DE-07** — Diagnostic en S9. Rapport produit avec snapshot + stratégies candidates.

---

## 8. Interface with other modules

| Event / Call | Emitter | Consumer | Payload |
|---|---|---|---|
| `health_indicator_updated(name, value, confidence)` | Diagnostics Engine | Observability (dashboard) | `{ name, value, confidence, timestamp }` |
| `get_health(name)` | Any module | Diagnostics Engine | Returns `HealthIndicator` or `None` |
| `get_all_health()` | Any module | Diagnostics Engine | Returns `dict[str, HealthIndicator]` |
| `get_last_known_good_position()` | Recovery Manager | Diagnostics Engine | Returns `Position` or `None` |
| `run_diagnosis(failure_report)` | Recovery Manager (S9) | Diagnostics Engine | Returns `DiagnosisReport` (§7.1) |
| `indicator_stale(name)` | Diagnostics Engine | Observability | `{ name, age_ms }` |

---

## 9. Guards

| ID | Guard | Evaluated by | When |
|----|-------|-------------|------|
| G400 | `health_indicator_exists(name)` | Diagnostics Engine | Before any get_health() call |
| G410 | `health_indicator_fresh(name)` | Diagnostics Engine | Before guard evaluation (MSM) |
| G420 | `at_least_one_position_source_healthy` | Diagnostics Engine | Before updating last_known_good_position |

---

## 10. Failure injection

The Diagnostics Engine exposes for simulation/demo mode:

```
inject_indicator_value(name: str, value: float) -> Result
  # Override a health indicator's value for the next N cycles.
  # After N cycles (default 5), the indicator returns to its normally
  # computed value.

inject_indicator_stale(name: str) -> Result
  # Force the named indicator to become stale immediately.
  # The indicator remains stale until fresh data is received.

simulate_slam_degradation(confidence: float) -> Result
  # Override localization_confidence to the given value.
  # Allows testing G70 failure, wd_slam_confidence, and recovery paths.
```

Injection test requirements:
- Each built-in health indicator can be overridden via `inject_indicator_value()`
- Stale injection causes all guards consuming that indicator to fail with `stale_indicator`
- SLAM degradation simulation triggers G70 failure at < 0.6 and watchdog at < 0.3
- After injection clears, the indicator returns to its computed value within 1 cycle
- `last_known_good_position` is testable: set good position, degrade GPS, verify position is retained

> **Req ID: DE-08** — Injection dégradation SLAM. simulate_slam_degradation() disponible en mode démo.

---

## 11. Observability

The Diagnostics Engine exposes:

- `all_indicators` — dict of all registered health indicators with current values
- `stale_indicators` — list of indicators past their stale threshold
- `degraded_indicators` — indicators below their warning threshold
- `last_known_good_position` — most recent valid position (or null)
- `diagnosis_history` — last N diagnosis reports
- `indicator_update_count` — total indicator updates since boot

---

## 12. Data contracts

### HealthIndicator

```json
{
  "name": "string (unique)",
  "value": "float | enum",
  "confidence": "float [0.0, 1.0]",
  "last_updated": "uint64 (monotonic)",
  "stale_threshold_ms": "uint64 > 0",
  "source": "enum (SENSOR, COMPUTED, EXTERNAL)"
}
```

### DiagnosisReport

```json
{
  "failure_report": "FailureReport",
  "health_snapshot": {
    "imu_health": "float",
    "gps_fix_quality": "uint8",
    "battery_level": "float",
    "localization_confidence": "float",
    "altitude_consistency": "float"
  },
  "stale_indicators": ["string"],
  "degraded_indicators": [
    {
      "name": "string",
      "value": "float",
      "threshold": "float",
      "trend": "enum (stable, declining, critical)"
    }
  ],
  "candidate_strategies": ["string"],
  "diagnosis_timestamp": "uint64 (monotonic)"
}
```

### Position (last_known_good)

```json
{
  "latitude": "double",
  "longitude": "double",
  "altitude_msl": "float",
  "timestamp": "uint64 (monotonic)",
  "source": "enum (GPS, SLAM, FUSED)"
}
```

---

## 13. Open questions

- Should `recover_slam` be defined now (as a minimal strategy with a single "reset SLAM" step) or deferred until the Diagnostics NLSpec is approved? Current approach: deferred, falls back to `recover_imu`.
- The `gps_hdop` indicator is defined but not consumed by any guard or watchdog yet. It should be integrated into G30 in a future revision (e.g., `gps_fix_quality >= 2 AND gps_hdop < 5.0`).
- `battery_temperature` is tracked but has no threshold yet. A future safety condition `sc_battery_temp_max` should be added when battery temperature data is reliable.

---

## 13. Definition of Done

- [ ] All built-in health indicators registered at boot and updated each cycle
- [ ] `imu_health` computed from gyro bias + accelerometer variance (10-sample window)
- [ ] `localization_confidence` consumed from SLAM port, falls back to 0.0 on stale
- [ ] `altitude_consistency` computed from baro/visual comparison
- [ ] Guards G20, G30, G40, G70 consume correct indicator data
- [ ] Stale indicator → guard fails with `stale_indicator` reason
- [ ] Low confidence indicator (< 0.2) → guard fails with `low_confidence` reason
- [ ] `wd_battery_critical` and `wd_geofence` thresholds monitored via diagnostics data
- [ ] SLAM confidence monitored: < 0.6 logged, < 0.3 for 3 cycles triggers watchdog
- [ ] `last_known_good_position` maintained and accessible
- [ ] Diagnosis report produced during S9 DIAGNOSING
- [ ] Strategy suggestions generated from diagnosis findings
- [ ] Failure injection for each indicator and SLAM degradation
- [ ] Observability data verified (all_indicators, stale_indicators, last_known_good_position)
- [ ] Open questions resolved and documented
