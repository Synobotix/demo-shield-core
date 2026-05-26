---
ID: DOC-ARCH-002
Revision: 1.0
Status: Approuvé
Author: Rémi Boivin
Approved by: Rémi Boivin (Architect)
Last modified: 2026-05-26
---

# Hexagonal Architecture

Shield Core follows a **hexagonal architecture (ports/adapters)**.

This choice is not aesthetic. It guarantees that the **business domain** remains
isolated from technical infrastructure (ROS 2, PX4, simulation, storage).
This is the prerequisite for a robotic platform to be testable,
maintainable, and evolvable without rewriting.

## Principle

```mermaid
graph TB
    subgraph App["Application (coordination)"]
        OR[Orchestrator<br/>Aucune logique métier]
    end
    subgraph Domain["Domaine (entités métier)"]
        SM[State Machine]
        RV[Recovery Manager]
        SF[Safety Monitor]
        DG[Diagnostics Engine]
    end
    PORTS["Ports (interfaces abstraites)"]
    subgraph Adapters["Adaptateurs (infrastructure)"]
        A1[Adaptateur ROS 2]
        A2[Adaptateur PX4]
        A3[Adaptateur Simulation]
    end

    Domain --> PORTS
    App --> Domain
    App --> PORTS
    PORTS --> A1
    PORTS --> A2
    PORTS --> A3
```

## Layer Structure

### Domain (innermost)

The domain is a set of purely business modules. It contains:
- no ROS, PX4, or framework imports
- no infrastructure dependencies
- no references to transport or middleware concepts

It defines the **ports** — abstract Python interfaces that
adapters will implement.

Unlike some restrictive interpretations, the domain includes
**complex business logic**, even in the form of state machines or
recovery managers. `StateMachine`, `RecoveryManager`, `SafetyMonitor`
and `DiagnosticsEngine` all belong to the domain — they have no
technical dependencies and their rules are purely business.

### Application

The application layer orchestrates calls between the domain and ports.
It contains **no business logic** — it coordinates, it does not decide.

It is the only layer that can:
- instantiate domain objects
- call ports
- manage scenarios (command sequences)

In the C4 breakdown, the Application layer contains only
**the Orchestrator** — a container with no business logic that receives
operator commands and coordinates calls to the domain.

### Metrics Collector — accepted exception

The `Metrics Collector` is in the domain even though it uses Prometheus
(client library). This is an **accepted exception** for the demo:
- The aggregation logic (percentiles, counters) is purely business
- Prometheus export is a technical detail that could be extracted
  into a dedicated adapter
- For the demo scope, the coupling is considered acceptable because Prometheus
  is an observability standard, not a business middleware

This decision will be revisited if the project adds a second export backend
(OTLP, DataDog, etc.) — at that point, a `MetricsExportPort` will be
created and the Prometheus export will become an adapter.

### Adapters (outer rings)

Each adapter implements a domain port. It bridges
the domain with external infrastructure.

| Adapter | Implemented Port | Technology |
|---|---|---|
| `ros2/` | SensorPort, ControlPort, TelemetryPort | ROS 2 Humble |
| `px4/` | ControlPort | PX4 Firmware / MAVSDK |
| `simulation/` | SensorPort, MapPort | Gazebo Harmonic |
| `telemetry/` | DiagnosticsPort | MQTT / Local file |
| `storage/` | ConfigPort | YAML / SQLite |

## Dependency Rules

1. **The domain NEVER depends on anything.** It is the center — no ROS, PX4, or adapter imports.
2. **The application layer depends on the domain** (it calls its services) and on the **ports** (interfaces).
3. **Adapters depend on the domain** (they implement the ports).
4. **The application never depends on adapters directly.** Dependency injection is the only mechanism that connects an adapter to the application.
5. **Business logic (state transitions, invariants, recovery, safety) stays in the domain**, even if it takes the form of a state machine or strategy orchestrator.

## Example: a port

```python
# domain/ports/sensor_port.py
class SensorPort(ABC):
    @abstractmethod
    def get_pose(self) -> Pose: ...
    @abstractmethod
    def get_imu(self) -> IMUReading: ...
    @abstractmethod
    def get_lidar(self) -> LidarScan: ...
```

The ROS 2 adapter implements this port by subscribing to topics.
The simulation adapter reads from Gazebo.
The domain never sees the difference.

## Why Hexagonal in Robotics?

"Classic" robotic architectures bind business logic to the middleware.
Consequence: impossible to test the mission engine without launching ROS,
impossible to simulate a sensor failure without hacking ROS code.

The hexagonal architecture enables:

- **Unit tests of the domain without a robot, without ROS, without a simulator**
- **Middleware changes without touching the business logic**
- **Controlled failure injection**: a test adapter can simulate
  any sensor failure mode
- **Scenario replay**: a replay adapter reads recordings
  through the same interface as ROS or simulation

---

## Change History

| Rev | Date | Author | Description |
|-----|------|--------|-------------|
| 1.0 | 2026-05-26 | Rémi Boivin | Initial creation |
