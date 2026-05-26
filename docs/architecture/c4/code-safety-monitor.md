# Code Diagram — Safety Monitor (C4 L4)

⚠ **Diagramme de conception** — sera régénéré depuis le code après implémentation.

**Scope:** Safety Monitor component.

Ce diagramme montre l'implémentation interne du Safety Monitor — la
structure de classes, les relations, et les patterns utilisés pour
gérer les watchdogs, évaluer les conditions de sécurité, et exécuter
le veto.

## Classes et relations

```plantuml
@startuml Code Diagram - Safety Monitor
!include <C4/C4_Component>
LAYOUT_TOP_DOWN()
HIDE_STEREOTYPE()

title Code Diagram — Safety Monitor Component

package "Infrastructure" {
    interface EventBus {
        + emit(event : str, payload : dict) : void
        + subscribe(event : str, handler : callable) : void
    }
}

package "Watchdog" {
    enum WatchdogState {
        UNREGISTERED
        REGISTERED
        ARMED
        FIRED
        CLEARED
    }

    enum WatchdogSource {
        SENSOR
        COMMS
        SOFTWARE
        EXTERNAL
    }

    enum FailureClass {
        DEGRADED
        CRITICAL
        TERMINAL
    }

    class WatchdogConfig {
        + name : str
        + source : WatchdogSource
        + timeout_ms : int
        + failure_class : FailureClass
        + auto_arm : bool
        + cooldown_ms : int
        + auto_clear : bool
    }

    class Watchdog {
        + config : WatchdogConfig
        + state : WatchdogState
        + timer : TimerHandle
        + fired_at : int | None
        + clear() : void
        + arm() : void
        + reset_timer() : void
    }

    class WatchdogRegistry {
        + built_in : list[Watchdog]
        + adapter : list[Watchdog]
        + by_name : dict[str, Watchdog]
        + register(config : WatchdogConfig) : Result
        + unregister(name : str) : Result
        + get(name : str) : Watchdog | None
    }

    WatchdogRegistry "1" *--> "*" Watchdog
    Watchdog --> WatchdogConfig
    Watchdog --> WatchdogState
    WatchdogConfig --> WatchdogSource
    WatchdogConfig --> FailureClass
}

package "Safety Conditions" {
    enum ConditionScope {
        ALL
        FLIGHT
        ARM_ONLY
    }

    enum ConditionSeverity {
        WARN
        BLOCK
    }

    class SafetyCondition {
        + name : str
        + condition : Expression
        + scope : ConditionScope
        + severity : ConditionSeverity
        + enabled : bool
        + evaluate(context : SystemContext) : ConditionResult
    }

    class ConditionRegistry {
        + built_in : dict[str, SafetyCondition]
        + adapter : dict[str, SafetyCondition]
        + register(condition : SafetyCondition) : Result
        + get_all_active() : list[SafetyCondition]
    }

    class ConditionResult {
        + passed : bool
        + condition_name : str
        + severity : ConditionSeverity
        + details : str | None
    }

    ConditionRegistry "1" *--> "*" SafetyCondition
    SafetyCondition --> ConditionScope
    SafetyCondition --> ConditionSeverity
    SafetyCondition ..> ConditionResult
}

package "Veto" {
    class VetoEvaluator {
        + evaluate(command : Command, context : SystemContext) : VetoResponse
        - match_scope(scope : ConditionScope, command : Command) : bool
        - check_timeout(start : int) : bool
    }

    class VetoResponse {
        + command : str
        + vetoed_by : list[str]
        + timestamp : int
        + current_state : str
        + system_snapshot : dict
        + is_allowed() : bool
    }

    VetoEvaluator --> ConditionRegistry
    VetoEvaluator ..> VetoResponse
}

package "Safety Monitor" {
    class SafetyMonitor {
        + watchdog_registry : WatchdogRegistry
        + condition_registry : ConditionRegistry
        + veto_evaluator : VetoEvaluator
        + event_bus : EventBus
        + active_conditions : list[SafetyCondition]
        + veto_count : dict[str, int]
        + last_veto : VetoResponse | None
        + eval_time_p99 : float
        + on_watchdog_fired(name : str) : void
        + on_command(command : Command) : VetoResponse
        + inject_safety_condition(name : str) : Result
        + simulate_heartbeat_loss(name : str) : Result
        - register_built_in_watchdogs() : void
        - register_built_in_conditions() : void
    }

    SafetyMonitor *--> WatchdogRegistry
    SafetyMonitor *--> ConditionRegistry
    SafetyMonitor *--> VetoEvaluator
    SafetyMonitor --> EventBus
    SafetyMonitor ..> VetoResponse
}

SafetyMonitor --> WatchdogRegistry : manages
SafetyMonitor --> ConditionRegistry : manages
SafetyMonitor --> VetoEvaluator : delegates
SafetyMonitor --> EventBus : publishes
VetoEvaluator --> ConditionRegistry : reads
VetoEvaluator ..> VetoResponse : creates

note right of SafetyMonitor::on_watchdog_fired
  Safety Monitor possède le Watchdog (timer, état ARMED/FIRED/CLEARED).
  Failure Detector référence le watchdog par name pour la logique de
  confirmation (ANOMALY/DEGRADED/CONFIRMED) — pas de duplication de timer.
  La frontière : Safety = "le timer a-t-il fire ?",
  Failure Detection = "le pattern de firings est-il confirmé ?"
end note

@enduml
```

## Relations entre classes

| Classe | Stéréotype | Responsabilité |
|---|---|---|
| `SafetyMonitor` | `Facade` | Point d'entrée unique : orchestre watchdogs, conditions, veto |
| `WatchdogRegistry` | `Repository` | Inventaire de tous les watchdogs avec lookup par nom |
| `Watchdog` | `Entity` | Instance individuelle avec état et timer |
| `WatchdogConfig` | `ValueObject` | Configuration immutable d'un watchdog |
| `ConditionRegistry` | `Repository` | Inventaire des conditions de sécurité |
| `SafetyCondition` | `Strategy` | Règle évaluable avec scope et sévérité |
| `VetoEvaluator` | `Service` | Logique d'évaluation du veto |
| `VetoResponse` | `DTO` | Résultat de l'évaluation |
| `EventBus` | `Interface` | Bus asynchrone — découple les émetteurs des consommateurs |

## Design patterns

- **Facade** : `SafetyMonitor` masque la complexité des sous-systèmes
- **Strategy** : `SafetyCondition` permet d'ajouter des règles sans modifier l'évaluateur
- **Repository** : `WatchdogRegistry` et `ConditionRegistry` centralisent l'accès aux données
- **Value Object** : `WatchdogConfig`, `VetoResponse` sont immutables et comparables par valeur
- **Observer** : `SafetyMonitor` publie `watchdog_fired` sur l'Event Bus — Failure Detector y est abonné

## Cycle de vie d'un watchdog

```
WatchdogRegistry.register(config)  →  Watchdog(state=REGISTERED)
    ↓
Watchdog.arm()                     →  Watchdog(state=ARMED, timer.start())
    ↓
[heartbeat reçu]                   →  Watchdog.reset_timer()
    ↓
[timeout atteint]                  →  Watchdog(state=FIRED)
    ↓
SafetyMonitor.on_watchdog_fired()  →  EventBus.emit("watchdog_fired", name)
    ↓                                           (consommé par Failure Detector)
Watchdog.clear()                   →  Watchdog(state=CLEARED)
    ↓
Watchdog.arm()                     →  Watchdog(state=ARMED)
```

## Contraintes d'implémentation

- `VetoEvaluator.evaluate()` doit s'exécuter en ≤ 5% du cycle time
- En cas de timeout d'évaluation, le défaut est `WARN` (commande autorisée),
  sauf pour `land` et `emergency_land` qui passent toujours en `BLOCK`
- `sc_safety_veto` est la seule condition qui ne peut pas être désactivée
