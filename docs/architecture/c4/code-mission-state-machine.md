# Code Diagram — Mission State Machine (C4 L4)

⚠ **Diagramme de conception** — sera régénéré depuis le code après implémentation.

**Scope:** Mission State Machine component.

Ce diagramme montre l'implémentation interne de la machine à états —
la structure de classes pour les états, transitions, guards, actions,
et le moteur d'exécution.

## Classes et relations

```plantuml
@startuml Code Diagram - Mission State Machine
!include <C4/C4_Component>
LAYOUT_TOP_DOWN()
HIDE_STEREOTYPE()

title Code Diagram — Mission State Machine Component

package "Infrastructure" {
    interface EventBus {
        + emit(event : str, payload : dict) : void
        + subscribe(event : str, handler : callable) : void
    }
}

package "Core" {
    class TransitionContext {
        + current_state : StateId
        + trigger : str
        + system_snapshot : dict
        + timestamp : int
        + command_params : dict | None
    }

    class TransitionResult {
        + success : bool
        + new_state : StateId
        + failed_guard : str | None
        + failed_action : str | None
        + rolled_back : bool
        + halted : bool
    }

    class GuardResult {
        + passed : bool
        + guard_id : str
        + rejected_at : int
        + system_snapshot : dict
    }

    class ActionResult {
        + success : bool
        + error : str | None
        + critical_failure : bool
    }
}

package "States" {
    enum StateId {
        S0_BOOT
        S1_IDLE
        S2_ARMED
        S3_TAKEOFF
        S4_NAVIGATING
        S5_LANDING
        S6_COMPLETED
        S7_FAILED
        S8_DETECTED
        S9_DIAGNOSING
        S10_RECOVERING
        S11_ESCALATED
    }

    class State {
        + id : StateId
        + is_terminal : bool
        + data : StateData
        + on_entry(context : TransitionContext) : void
        + on_exit(context : TransitionContext) : void
    }

    class StateData {
        + last_mission_result : str | None
        + arm_timestamp : int | None
        + target_altitude : float | None
        + failure_cause : str | None
        + failure_timestamp : int | None
        + active_recovery_plan : str | None
        + frozen_snapshot : dict | None
    }

    State --> StateId
    State *--> StateData
}

package "Transitions" {
    class Transition {
        + from : StateId
        + to : StateId
        + trigger : str
        + guards : list[Guard]
        + actions : list[Action]
        + can_fire(context : TransitionContext) : GuardResult
        + execute(context : TransitionContext) : TransitionResult
    }

    class TransitionTable {
        + transitions : dict[str, Transition]
        + forbidden : list[ForbiddenTransition]
        + find(from : StateId, trigger : str) : Transition | None
        + validate_all() : list[ValidationError]
    }

    class ForbiddenTransition {
        + from : StateId
        + to : StateId
        + reason : str
    }

    TransitionTable "1" *--> "*" Transition
    TransitionTable "1" *--> "*" ForbiddenTransition
    Transition --> Guard
    Transition --> Action
    Transition ..> TransitionResult
    Guard ..> GuardResult
}

package "Guards" {
    class Guard {
        + id : str
        + description : str
        + evaluator : callable
        + evaluate(context : TransitionContext) : GuardResult
    }

    class GuardRegistry {
        + guards : dict[str, Guard]
        + register(id : str, guard : Guard) : void
        + evaluate_all(guards : list[Guard], context : TransitionContext) : list[GuardResult]
    }

    GuardRegistry "1" *--> "*" Guard
}

package "Actions" {
    class Action {
        + id : str
        + description : str
        + critical : bool
        + executor : callable
        + rollback : Action | None
        + execute(context : TransitionContext) : ActionResult
        + rollback_action(context : TransitionContext) : void
    }

    class ActionRegistry {
        + actions : dict[str, Action]
        + register(id : str, action : Action) : void
    }

    ActionRegistry "1" *--> "*" Action
    Action --> ActionResult
    Action --> Action : rollback
}

package "State Machine Engine" {
    class StateMachine {
        + current_state : State
        + transition_table : TransitionTable
        + guard_registry : GuardRegistry
        + action_registry : ActionRegistry
        + transition_logger : TransitionLogger
        + event_bus : EventBus
        + halted : bool
        + last_transition : TransitionResult | None
        + in_recovery : bool
        + transition_count : int
        + failure_count : int
        + fire(trigger : str, context : TransitionContext) : TransitionResult
        - validate_and_execute(transition : Transition, context : TransitionContext) : TransitionResult
        - execute_with_rollback(transition : Transition, context : TransitionContext) : TransitionResult
        - handle_critical_failure(action : Action, result : ActionResult) : void
    }

    class TransitionLogger {
        + log(entry : TransitionLogEntry) : void
        + get_history() : list[TransitionLogEntry]
        + get_last_n(n : int) : list[TransitionLogEntry]
    }

    class TransitionLogEntry {
        + from : StateId
        + to : StateId
        + trigger : str
        + timestamp : int
        + guard_results : list[GuardResult]
        + action_results : list[ActionResult]
    }

    StateMachine *--> State : current
    StateMachine *--> TransitionTable
    StateMachine --> GuardRegistry
    StateMachine --> ActionRegistry
    StateMachine *--> TransitionLogger
    StateMachine --> EventBus
    TransitionLogger *--> "*" TransitionLogEntry
}

StateMachine --> State : reads/writes
StateMachine ..> TransitionResult : produces

note right of TransitionContext
  TransitionContext transporte le contexte de la transition courante :
  - current_state : l'état source avant transition
  - trigger : le nom du trigger qui a initié la transition
  - system_snapshot : état système gelé au moment du fire()
  - timestamp : horloge monotone
  - command_params : paramètres supplémentaires (ex: altitude pour takeoff)
end note

@enduml
```

## Relations entre classes

| Classe | Stéréotype | Responsabilité |
|---|---|---|
| `StateMachine` | `Facade / State` | Point d'entrée unique : reçoit les triggers, exécute les transitions |
| `State` | `State` | État avec données associées et hooks entry/exit |
| `Transition` | `Rule` | Lien from→to avec guards + actions |
| `TransitionTable` | `Repository` | Table de routage des transitions (dont les transitions interdites) |
| `Guard` | `Specification` | Précondition évaluable avant transition |
| `Action` | `Command` | Effet de bord exécuté pendant la transition |
| `TransitionLogger` | `Observer` | Enregistre chaque transition pour rejeu et audit |
| `TransitionLogEntry` | `DTO` | Enregistrement immuable d'une transition |
| `TransitionContext` | `DTO` | Contexte transporté pendant une transition |
| `EventBus` | `Interface` | Bus asynchrone — découple les émetteurs des consommateurs |

## Design patterns

- **State** : Chaque `State` encapsule le comportement entry/exit
- **Specification** : `Guard` est une spécification composable
- **Command** : `Action` encapsule une opération avec rollback
- **Repository** : `TransitionTable`, `GuardRegistry`, `ActionRegistry`
- **Observer** : `TransitionLogger` observe et enregistre chaque transition
- **Facade** : `StateMachine` unifie l'accès à tous les sous-systèmes

## Flux d'exécution d'une transition

```
StateMachine.fire(trigger, context: TransitionContext)
    ↓
TransitionTable.find(current_state.id, trigger)
    ↓ (not found → GuardRejected, transition interdite → InvariantViolation)
Transition.guards → GuardRegistry.evaluate_all()
    ↓ (échec → GuardRejected, state unchanged)
Transition.actions → execute_with_rollback()
    ├── succès → State.on_exit() → new State.on_entry()
    └── échec non-critical → Action.rollback_action() → state unchanged
    └── échec critical → handle_critical_failure() → HALT
    ↓
TransitionLogger.log(entry)
    ↓
TransitionResult
```

## Transitions interdites

Les transitions interdites sont vérifiées à l'init via
`TransitionTable.validate_all()`. Toute transition interdite qui
firerait à runtime est une `InvariantViolation` — le système émet
une alerte et entre en mode HALT.
