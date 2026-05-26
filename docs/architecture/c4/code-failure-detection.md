# Code Diagram — Failure Detector (C4 L4)

⚠ **Diagramme de conception** — sera régénéré depuis le code après implémentation.

**Scope:** Failure Detector component.

Ce diagramme montre l'implémentation interne du Failure Detector — la
structure de classes pour la confirmation des défaillances, le pattern
matching, et l'émission des événements de transition.

## Classes et relations

```plantuml
@startuml Code Diagram - Failure Detector
!include <C4/C4_Component>
LAYOUT_TOP_DOWN()
HIDE_STEREOTYPE()

title Code Diagram — Failure Detector Component

package "Infrastructure" {
    interface EventBus {
        + emit(event : str, payload : dict) : void
        + subscribe(event : str, handler : callable) : void
    }
}

package "Confirmation" {
    enum ConfirmationLevel {
        ANOMALY
        DEGRADED
        CONFIRMED
    }

    enum FailureSeverity {
        DEGRADED
        CRITICAL
        TERMINAL
    }

    enum FailureSource {
        SENSOR
        COMMS
        SOFTWARE
        EXTERNAL
    }

    class ConfirmationCounter {
        + recent_firings : deque[bool]
        + window_size : int
        + threshold : int
        + record_firing() : void
        + get_level() : ConfirmationLevel
        + reset() : void
    }

    class FailureReport {
        + source : FailureSource
        + severity : FailureSeverity
        + watchdog_id : str
        + trigger_count : int
        + detection_latency_ms : int
        + system_snapshot : dict
        + frozen_at : int
    }

    ConfirmationCounter ..> ConfirmationLevel
    FailureReport --> FailureSource
    FailureReport --> FailureSeverity
}

package "Watchdog Adapter" {
    class WatchdogAdapter {
        + name : str
        + source : FailureSource
        + failure_class : FailureSeverity
        + counter : ConfirmationCounter
        + adaptation_action : Adaptation | None
        + on_watchdog_fired() : ConfirmationLevel
        + clear() : void
    }

    class Adaptation {
        + name : str
        + action : str
        + revert_on_clear : bool
        + apply() : void
        + revert() : void
    }

    WatchdogAdapter *--> ConfirmationCounter
    WatchdogAdapter --> Adaptation
}

package "Failure Detector" {
    class FailureDetector {
        + adapters : dict[str, WatchdogAdapter]
        + event_bus : EventBus
        + confirmed_failures : int
        + anomaly_count : int
        + spurious_events : int
        + on_watchdog_fired(name : str) : void
        + on_heartbeat_lost(name : str) : void
        + inject_failure(watchdog_name : str) : Result
        - check_confirmation(adapter : WatchdogAdapter) : ConfirmationLevel
        - trigger_failure(report : FailureReport) : void
        - handle_spurious(report : FailureReport) : void
    }

    FailureDetector *--> "*" WatchdogAdapter
    FailureDetector --> EventBus
    WatchdogAdapter --> FailureReport : creates
}

package "Adaptations" {
    class AdaptationRegistry {
        + adaptations : dict[str, Adaptation]
        + register(name : str, adaptation : Adaptation) : void
        + get_for_watchdog(name : str) : Adaptation | None
    }

    AdaptationRegistry "1" *--> "*" Adaptation
}

FailureDetector --> AdaptationRegistry
FailureDetector ..> FailureReport : emits via EventBus
FailureDetector --> WatchdogAdapter : manages
WatchdogAdapter ..> ConfirmationLevel : produces

note right of WatchdogAdapter
  WatchdogAdapter référence un watchdog du Safety Monitor par name.
  Il ne possède PAS de timer — il partage l'identité du watchdog
  avec Safety Monitor via le name.
  Safety Monitor = timer + état ARMED/FIRED/CLEARED (le "quand")
  Failure Detector = confirmation ANOMALY/DEGRADED/CONFIRMED (le "quoi")
end note

@enduml
```

## Relations entre classes

| Classe | Stéréotype | Responsabilité |
|---|---|---|
| `FailureDetector` | `Facade / Controller` | Point d'entrée : reçoit les events watchdogs, émet les rapports |
| `WatchdogAdapter` | `Adapter` | Fait le pont entre un watchdog (Safety Monitor) et la logique de confirmation |
| `ConfirmationCounter` | `Value Object` | Fenêtre glissante (3/5, 2/3) qui détermine le niveau de confirmation |
| `FailureReport` | `DTO` | Rapport gelé au moment de la confirmation |
| `Adaptation` | `Command` | Action à exécuter en mode DEGRADED |
| `AdaptationRegistry` | `Repository` | Catalogue des adaptations par watchdog |
| `EventBus` | `Interface` | Bus asynchrone — découple les émetteurs des consommateurs |

### Frontière Safety Monitor / Failure Detector

| Module | Possède | Logique |
|---|---|---|
| **Safety Monitor** | `Watchdog` (timer, état ARMED/FIRED/CLEARED) | "Le timer a-t-il fire ?" |
| **Failure Detector** | `WatchdogAdapter` (référence par name, pas de timer) | "Le pattern de firings est-il confirmé ?" |

Les deux modules partagent l'identité du watchdog via `name` mais ne dupliquent
pas le timer. Safety Monitor émet `watchdog_fired(name)` sur l'Event Bus.
Failure Detector consomme l'événement et applique la logique de confirmation.

## Logique de confirmation

```
EventBus abonné à "watchdog_fired"
    ↓
FailureDetector.on_watchdog_fired(name)
    ↓
WatchdogAdapter.on_watchdog_fired()
    ↓
ConfirmationCounter.record_firing()
    ↓
ConfirmationCounter.get_level()
    ├── ANOMALY   → log + observable (pas de changement d'état)
    ├── DEGRADED  → AdaptationRegistry.get_for_watchdog().apply() + alert
    └── CONFIRMED → FailureDetector.trigger_failure(report)
                      ↓
                    EventBus.emit("failure_confirmed", report)
                      ↓ (consommé par Mission State Machine → S4 → S7 FAILED)
```

### Règles de confirmation

| Niveau | Condition | Conséquence |
|---|---|---|
| `ANOMALY` | 1 watchdog fired OU 1 health indicator < threshold | Loggé, observable |
| `DEGRADED` | 2/3 mêmes cycles OU 2+ watchdogs même source | Adaptation + alerte |
| `CONFIRMED` | 3/5 cycles OU 2+ sources différentes | S4 → S7 FAILED |

### Sources EXTERNAL

Les watchdogs EXTERNAL (battery, geofence) skip la confirmation :
`ConfirmationCounter.get_level()` retourne directement `CONFIRMED`.

### Événements spurious

Si un watchdog SENSOR fire hors de S4 NAVIGATING :
l'événement est marqué `spurious`, le compteur est reset.
COMMS et EXTERNAL déclenchent toujours `failure_confirmed`.
