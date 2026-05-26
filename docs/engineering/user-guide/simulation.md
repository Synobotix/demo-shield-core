# Simulation

The simulation layer implements the **ports** defined by the domain:
`SensorPort`, `ControlPort`, `TelemetryPort`. It allows running the
demo without real hardware.

## Architecture

```
┌──────────┐     ports     ┌──────────────┐
│ Domaine  │ ◄───────────► │  Simulation  │
│ (métier) │   interfaces  │  (adapteur)  │
└──────────┘               └──────────────┘
```

The simulation is interchangeable with real hardware — the domain
does not tell the difference (hexagonal principle).

## Simulated Sensors

| Sensor | Port | Data Produced |
|--------|------|---------------|
| `SimAltitude` | `SensorPort` | Altitude (m), configurable noise |
| `SimVelocity` | `SensorPort` | Linear/angular velocity (m/s, rad/s) |
| `SimBattery` | `SensorPort` | Battery level (%), configurable drain |
| `SimGPS` | `SensorPort` | GPS position, fix quality |
| `SimIMU` | `SensorPort` | Acceleration, gyroscope |

## Modify a Simulated Sensor

Simulated sensors inherit from a common `ISimulatedSensor` interface:

```cpp
// src/platform/simulation/sim_sensor.h
class ISimulatedSensor {
public:
    virtual ~ISimulatedSensor() = default;
    virtual void update() = 0;           // appelé à chaque tick
    virtual void inject_failure(const FailureConfig& cfg) = 0;
    virtual void reset() = 0;
};
```

To add a new sensor, create a class that implements
`ISimulatedSensor` and register it in `SimulationEngine`.

## Simulated Failure Modes

Failure modes are defined in the YAML scenario (see
[Scenarios](scenarios.md)). Each simulated sensor supports:

| Mode | Effect on `update()` |
|------|----------------------|
| `stuck` | The read value no longer changes |
| `drift` | A drift is added at each tick |
| `noise_burst` | The noise standard deviation is multiplied |
| `dropout` | `SensorPort::read()` returns `std::nullopt` |

## Simulation loop

```
SimulationEngine::tick()
    ↓
pour chaque capteur simulé :
    SimAltitude.update()        # applique bruit + panne active
    SimVelocity.update()
    SimBattery.update()
    ...
    ↓
pour chaque port :
    SafetyMonitor.on_command()  # évalue veto
    FailureDetector.evaluate()  # confirmation
    StateMachine.fire()         # transition si nécessaire
    RecoveryManager.tick()      # avancement plan si actif
```

## Simulation Control from CLI

```sh
# Change frequency
./build/src/demo_shield_core --frequency 100

# Number of ticks
./build/src/demo_shield_core --ticks 500

# Random seed for reproducibility
./build/src/demo_shield_core --seed 42

# Verbose mode (display each tick)
./build/src/demo_shield_core --verbose

# Export metrics as JSON
./build/src/demo_shield_core --output metrics.json
```

## Nominal Scenario (No Fault)

```sh
./build/src/demo_shield_core --scenario nominal
```

In this mode, no sensor fails. Useful for validating
that the system maintains the loop without false detection.
