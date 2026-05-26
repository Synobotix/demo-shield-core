---
ID: DOC-ARCH-007
Revision: 1.0
Status: Approved
Author: Rémi Boivin
Approved by: Rémi Boivin (Architect)
Last modified: 2026-05-26
---

# Containers (C4 L2)

This diagram breaks down Shield Core into **deployable containers** —
the software blocks that communicate with each other. The separation into three
groups (Application, Domain, Adapters) embodies the hexagonal architecture.

**Key takeaways :**
- The **Domain** contains only pure Python — zero ROS, PX4 or middleware dependencies. It includes business logic — even state machines and recovery management.
- The **Application** coordinates without business logic: it calls the domain and ports.
- The **Adapters** are interchangeable: replacing ROS 2 with gRPC only touches an adapter container.
- Arrows all point **towards the center**: the domain does not know its adapters.

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

LAYOUT_TOP_DOWN()
LAYOUT_WITH_LEGEND()

Person(op, "Operator", "Launches and supervises missions")

System_Boundary(sc, "Shield Core") {
    Container(oi, "Operator Interface", "CLI / Dashboard")

    Container_Boundary(application, "Application") {
        Container(or, "Orchestrator", "Python / asyncio", "Coordinates scenario execution")
    }

    Container_Boundary(domain, "Domain") {
        Container(sm, "State Machine", "Pure Python", "Mission lifecycle — transitions, guards, invariants")
        Container(rv, "Recovery Manager", "Pure Python", "Selection and execution of recovery strategies")
        Container(sa, "Safety Monitor", "Pure Python", "Watchdogs, safety conditions, veto")
        Container(di, "Diagnostics Engine", "Pure Python", "Continuous system health evaluation")
        Container(pl, "Policy Engine", "Pure Python", "Business rules")
        Container(me, "Metrics Collector", "Python / Prometheus", "Observability")
    }

    Container_Boundary(adapters, "Adapters") {
        Container(r2, "ROS 2 Bridge", "ROS 2 Humble / rclpy", "Domain ↔ ROS bridge")
        Container(px, "PX4 Adapter", "MAVSDK", "Firmware communication")
        Container(gb, "Gazebo Bridge", "Gazebo Harmonic", "Simulation interface")
        Container(mq, "MQTT Exporter", "MQTT / Mosquitto", "Telemetry export")
    }
}

System_Ext(drone, "Physical drone", "PX4 / Holybro")
System_Ext(sim, "Simulator", "Gazebo Harmonic")

Rel(op, oi, "Uses")
Rel(oi, or, "Commands")
Rel(or, sm, "Transitions")
Rel(or, rv, "Triggers")
Rel(sm, sa, "Checks")
Rel(sm, di, "Reports")
Rel(rv, sa, "Consults")
Rel(rv, di, "Consults")
Rel(di, pl, "Evaluates")
Rel(di, me, "Exports")
Rel(or, r2, "Sends")
Rel(r2, px, "MAVLink")
Rel(r2, gb, "gz-transport")
Rel(me, mq, "Publishes")

Rel(sc, drone, "Flight commands")
Rel(sc, sim, "Configuration")

SHOW_LEGEND()
@enduml
```

## Containers

| Group | Container | Responsibility | Technology |
|---|---|---|---|---|
| **Application** | **Orchestrator** | Coordinates scenario execution — no business logic | Python / asyncio |
| **Domain** | **State Machine** | Mission lifecycle: transitions, guards, invariants | Pure Python |
| **Domain** | **Recovery Manager** | Selection and execution of recovery strategies | Pure Python |
| **Domain** | **Safety Monitor** | Watchdogs, safety conditions, veto power | Pure Python |
| **Domain** | **Diagnostics Engine** | Continuous system health evaluation | Pure Python |
| **Domain** | **Policy Engine** | Business rule evaluation | Pure Python |
| **Domain** | **Metrics Collector** | Observability metrics aggregation | Python / Prometheus |
| **Adapters** | **ROS 2 Bridge** | Bridge between domain ports and ROS 2 | ROS 2 Humble / rclpy |
| **Adapters** | **PX4 Adapter** | Communication with PX4 firmware via ControlPort | MAVSDK |
| **Adapters** | **Gazebo Bridge** | Simulation interface via SensorPort | Gazebo Harmonic / gz-transport |
| **Adapters** | **MQTT Exporter** | Real-time telemetry export via DiagnosticsPort | MQTT / Mosquitto |

---

## Change History

| Rev | Date | Author | Description |
|-----|------|--------|-------------|
| 1.0 | 2026-05-26 | Rémi Boivin | Initial creation — C4 L2 containers |
