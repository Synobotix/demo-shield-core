# Quick Start

## Launch the Demo

```sh
./build/src/demo_shield_core
```

The demonstration loop runs 200 ticks at ~50 Hz (about 4 seconds).

## What Happens

At each tick, the system:
1. **Simulates** a sensor reading (altitude, velocity, battery, GPS)
2. **Computes** Shadow Kalman confidence between expected and actual values
3. **Evaluates** safety rules (altitude min/max, velocity, battery)
4. **Detects** anomalies and applies confirmation (ANOMALY → DEGRADED → CONFIRMED)
5. **Triggers** recovery if a failure is confirmed
6. **Transitions** the state machine according to results

### Timeline

| Ticks | Event |
|---|---|
| 0–99 | Nominal operation. Normal sensors, confidence ~1.0 |
| 100 | Fault injection: "stuck" sensor |
| 100–102 | Shadow Kalman detects divergence, confidence < 0.5 |
| 103–105 | Confirmation ANOMALY → DEGRADED → CONFIRMED |
| 106 | Recovery triggered → transition S4 NAVIGATING → S7 FAILED |
| 107–200 | Recovery plan execution (landing) |

## Expected Output

```
=== demo-shield-core: Safety Heartbeat ===
[TICK 100] Sensor stuck failure injected
[SHADOW] Divergence detected! confidence=0.32
[TICK 101] Descent rate exceeds 2 m/s below 5m altitude → action: 1 (LandImmediately)
[RECOVERY] Land initiated
=== Demo complete ===
```

### Line Interpretation

| Line | Meaning |
|---|---|
| `[TICK 100] Sensor stuck failure injected` | The simulation injected a "stuck sensor" fault |
| `[SHADOW] Divergence detected! confidence=0.32` | The Kalman filter detects a gap between actual and expected |
| `[TICK 101] Descent rate exceeds 2 m/s below 5m...` | A safety rule is violated → recovery triggered |
| `[RECOVERY] Land initiated` | The `land_immediately` strategy is executed |

## After the Demo

- Check the metrics exposed by the [Diagnostics Port](../architecture/domain-boundaries.md#contexte--diagnostics)
- Replay the scenario with a modified configuration (see [Scenarios](scenarios.md))
- Switch to advanced simulation mode (see [Simulation](simulation.md))
