# Components (C4 L3)

This diagram descends to the **internal component** level of each
container. It shows how responsibilities are distributed inside
the boundaries and how components collaborate via the
Event Bus.

**Key takeaways :**
- The Event Bus is the **central nervous system** — everything goes through it
- The Failure Detector is the only component that **listens passively** and triggers events
- Safety Monitor has a **veto power** — it can cancel a command without going through the orchestrator
- Transition Logger records **all** transitions — nothing is lost

## Orchestrator

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Component.puml

LAYOUT_TOP_DOWN()
LAYOUT_WITH_LEGEND()

Container_Boundary(orchestrator, "Orchestrator") {
    Component(sc, "Scenario Manager", "Python", "Loads and orchestrates scenarios")
    Component(ex, "Execution Engine", "Python", "Execution engine")
    Component(ev, "Event Bus", "Python", "Asynchronous event bus")
}

Container_Boundary(state_machine, "State Machine") {
    Component(ms, "Mission State Machine", "Python", "Formal state machine")
    Component(tr, "Transition Logger", "Python", "Records every transition")
}

Container_Boundary(recovery, "Recovery Manager") {
    Component(fd, "Failure Detector", "Python", "Anomaly detection")
    Component(rs, "Recovery Strategist", "Python", "Strategy selection")
    Component(rp, "Recovery Plan Executor", "Python", "Plan execution")
}

Container_Boundary(safety, "Safety Monitor") {
    Component(sm, "Safety Monitor", "Python", "Continuous safety evaluation")
    Component(wd, "Watchdog Timer", "Python", "Guard timer")
    Component(vt, "Safety Veto", "Python", "Cancels dangerous commands")
}

Container_Boundary(diagnostics, "Diagnostics Engine") {
    Component(de, "Diagnostics Engine", "Python", "Health indicator aggregation")
    Component(hi, "Health Indicators", "Python", "Interpreted metrics")
    Component(al, "Alert Manager", "Python", "Alert management")
}

Container_Boundary(policy, "Policy Engine") {
    Component(pe, "Policy Engine", "Python", "Rule evaluation")
    Component(pr, "Policy Registry", "Python", "Rule storage")
}

Rel(sc, ev, "Emits events")
Rel(ev, ex, "Distributes")
Rel(ex, ms, "Transitions")
Rel(ms, ev, "State changed")
Rel(fd, ev, "Anomaly")
Rel(fd, rs, "Diagnostic")
Rel(rs, rp, "Plan")
Rel(rp, ev, "Result")
Rel(ev, sm, "Safety events")
Rel(sm, wd, "Monitors")
Rel(sm, vt, "Veto")
Rel(ev, de, "Diagnostic events")
Rel(de, hi, "Updates")
Rel(de, al, "Triggers")
@enduml
```

## Main data flow

```plantuml
@startuml
participant Operator as "Operator"
participant Orchestrator as "Orchestrator"
participant StateMachine as "State Machine"
participant FailureDetector as "Failure Detector"
participant Recovery as "Recovery"
participant Adapters as "Adapters (ROS/PX4/Sim)"

Operator -> Orchestrator: start_mission(scenario)
Orchestrator -> StateMachine: transition(ARMED)
StateMachine -> Adapters: arm()
Adapters --> StateMachine: armed OK
StateMachine -> Orchestrator: state_changed(ARMED)
Orchestrator -> StateMachine: transition(TAKEOFF)

loop Every 20ms
    Adapters --> FailureDetector: telemetry_frame
    FailureDetector -> FailureDetector: evaluate_health()

    alt Failure detected
        FailureDetector -> Orchestrator: failure_event(detected)
        Orchestrator -> Recovery: diagnose()
        Recovery -> Adapters: diagnostic_action

        alt Recovery succeeded
            Recovery -> Orchestrator: recovery_resolved
            Orchestrator -> StateMachine: resume()
        else Recovery failed
            Recovery -> Orchestrator: recovery_escalated
            Orchestrator -> StateMachine: emergency_land()
        end
    end
end
@enduml
```

## Components by domain

| Domain | Component | Responsibility |
|---|---|---|
| **Mission** | `ScenarioManager` | Loads and orchestrates a demonstration scenario |
| **Mission** | `MissionStateMachine` | Formal mission state machine |
| **Mission** | `TransitionLogger` | Records every transition for replay |
| **Recovery** | `FailureDetector` | Evaluates system health and detects anomalies |
| **Recovery** | `RecoveryStrategist` | Selects the appropriate strategy for the failure type |
| **Recovery** | `RecoveryPlanExecutor` | Executes the recovery plan step by step |
| **Safety** | `SafetyMonitor` | Continuously evaluates safety conditions |
| **Safety** | `Watchdog` | Guard timer with configurable trigger |
| **Safety** | `SafetyVeto` | Cancels commands violating safety rules |
| **Diagnostics** | `DiagnosticsEngine` | Aggregates and interprets health indicators |
| **Diagnostics** | `HealthIndicator` | Interpreted metric with thresholds |
| **Diagnostics** | `AlertManager` | Triggers and categorizes alerts |
| **Policy** | `PolicyEngine` | Evaluates business rules |
| **Policy** | `PolicyRegistry` | Stores active rules |
