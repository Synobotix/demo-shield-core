# Demo Scenarios

Scenarios are defined in `config/scenarios/`. They allow you to
modify the demo behavior without recompiling.

## Scenario Structure

```yaml
# config/scenarios/basic.yaml
name: "basic"
description: "Nominal scenario with fault injection at tick 100"
ticks: 200
frequency_hz: 50

sensors:
  altitude:
    initial: 10.0        # meters
    noise_std: 0.05       # gaussian noise
  velocity:
    initial: 0.0
    noise_std: 0.02
  battery:
    initial: 100.0        # percentage
    drain_per_tick: 0.01  # simulated drain

failure_injection:
  tick: 100
  type: "stuck_sensor"    # see types below
  params:
    sensor: "altitude"
    value: 10.0           # stuck value

safety_rules:
  altitude_min: 1.0
  altitude_max: 50.0
  descent_rate_max: 2.0
  velocity_max_linear: 5.0
  velocity_max_angular: 1.5
  battery_min: 10.0

recovery:
  strategy: "land_immediately"
```

## Fault Injection Types

| Type | Behavior | Parameters |
|------|----------|------------|
| `stuck_sensor` | The sensor stays stuck at a fixed value | `sensor`, `value` |
| `drift` | The sensor drifts linearly | `sensor`, `drift_rate` |
| `noise_burst` | Amplified noise for N ticks | `sensor`, `noise_std`, `duration` |
| `dropout` | No sensor data for N ticks | `sensor`, `duration` |
| `comms_loss` | Simulated ROS/PX4 heartbeat loss | `target` (ros2/px4), `duration` |

## Create a Custom Scenario

Create a YAML file in `config/scenarios/`:

```yaml
# config/scenarios/my-test.yaml
name: "my-test"
ticks: 500
frequency_hz: 100

failure_injection:
  tick: 200
  type: "drift"
  params:
    sensor: "velocity"
    drift_rate: 0.1       # +0.1 m/s per tick

recovery:
  strategy: "recover_comms_ros"
```

Launch it:

```sh
./build/src/demo_shield_core --scenario my-test
```

## Modify the Default Configuration

Edit `config/default.yaml` to change global parameters
(safety rules, watchdogs, recovery strategies).

```yaml
# config/default.yaml
safety:
  veto_timeout_percent: 5     # % of cycle time
  watchdog_default_timeout_ms: 1000

recovery:
  max_duration_ms: 10000      # 10s max for recovery
  queue_depth: 1               # max queue depth

mission:
  transition_log_enabled: true
```

## Run Without Injection

```sh
./build/src/demo_shield_core --scenario nominal --no-injection
```

Useful for validating nominal behavior before adding a fault.
