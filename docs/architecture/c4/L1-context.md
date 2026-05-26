---
ID: DOC-ARCH-006
Revision: 1.0
Status: Approved
Author: Rémi Boivin
Approved by: Rémi Boivin (Architect)
Last modified: 2026-05-26
---

# System Context (C4 L1)

This diagram shows the **system perimeter** and its interactions with
the outside world. Shield Core is not an isolated system — it integrates
with a physical or simulated drone, exposes interfaces to a human
operator, and feeds an observability dashboard.

**Key takeaways :**
- The operator does not talk directly to the drone — everything goes through Shield Core
- The simulator and the physical drone are interchangeable (same interface)
- The dashboard is a data consumer, not a controller: it observes without commanding
- The CLI enables automation and failure injection — essential for demos

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml

LAYOUT_TOP_DOWN()
LAYOUT_WITH_LEGEND()

Person(op, "Human operator", "Launches missions, views status")
System(sc, "Shield Core", "Robotic demonstration platform")
System(drone, "Physical drone", "PX4 / Holybro X500")
System(sim, "Simulator", "Gazebo Harmonic")
System(ui, "Dashboard", "Real-time observability")
System(cli, "CLI / Scripts", "Automation and injection")

Rel(op, sc, "Launches a mission")
Rel(sc, op, "Telemetry, alerts")
Rel(sc, drone, "Flight commands")
Rel(drone, sc, "Telemetry, IMU, GPS")
Rel(sc, sim, "Simulation configuration")
Rel(sim, sc, "Simulated sensors")
Rel(sc, ui, "Metrics, diagnostics")
Rel(ui, op, "Visualization")
Rel(cli, sc, "Orchestration")
@enduml
```

## External actors

| Actor | Description |
|---|---|
| **Human operator** | Launches missions, views status, makes decisions |
| **Physical drone** | Target platform (PX4 on Holybro X500 or similar) |
| **Simulator** | Gazebo Harmonic with simulated worlds and sensors |
| **Dashboard** | Real-time observability interface (Streamlit / Web) |
| **CLI** | Launch scripts, failure injection, replay |
