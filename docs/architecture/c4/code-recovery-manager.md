# Code Diagram — Recovery Manager (C4 L4)

⚠ **Diagramme de conception** — sera régénéré depuis le code après implémentation.

**Scope:** Recovery Manager component (Recovery Strategist + Recovery Plan Executor).

Ce diagramme montre l'implémentation interne du Recovery Manager — la
structure de classes pour la sélection de stratégie, l'exécution des
plans de reprise, la gestion de la concurrence, et l'interface de
replay.

## Classes et relations

```plantuml
@startuml Code Diagram - Recovery Manager
!include <C4/C4_Component>
LAYOUT_TOP_DOWN()
HIDE_STEREOTYPE()

title Code Diagram — Recovery Manager Component

package "Infrastructure" {
    interface EventBus {
        + emit(event : str, payload : dict) : void
        + subscribe(event : str, handler : callable) : void
    }
}

package "Strategy" {
    enum FailureSource {
        SENSOR
        COMMS
        SOFTWARE
        EXTERNAL
    }

    class RecoveryStrategy {
        + name : str
        + trigger_source : list[FailureSource]
        + trigger_watchdog : list[str]
        + steps : list[RecoveryStep]
        + max_duration_ms : int
        + fallback_strategy : str | None
        + replay_safe : bool
    }

    class RecoveryStep {
        + name : str
        + action : str
        + success_condition : str
        + timeout_ms : int
        + critical : bool
        + rollback_action : str | None
    }

    class StrategyRegistry {
        + strategies : dict[str, RecoveryStrategy]
        + register(strategy : RecoveryStrategy) : Result
        + select(failure_report : FailureReport) : RecoveryStrategy
        + get(name : str) : RecoveryStrategy | None
    }

    RecoveryStrategy "1" *--> "*" RecoveryStep
    StrategyRegistry "1" *--> "*" RecoveryStrategy : registered
}

package "Plan Execution" {
    class RecoveryPlan {
        + strategy : RecoveryStrategy
        + current_step_index : int
        + start_time : int
        + step_results : list[StepResult]
        + is_complete() : bool
        + get_current_step() : RecoveryStep | None
        + advance() : void
    }

    class StepResult {
        + step_name : str
        + success : bool
        + duration_ms : int
        + error : str | None
        + timestamp : int
    }

    class RecoveryPlanExecutor {
        + execute_step(plan : RecoveryPlan, context : SystemContext) : StepResult
        + execute_plan(plan : RecoveryPlan, context : SystemContext) : PlanResult
        - handle_step_timeout(step : RecoveryStep) : StepResult
        - handle_step_failure(step : RecoveryStep, result : StepResult) : StepResult
        - execute_rollback(step : RecoveryStep) : void
    }

    enum PlanResult {
        SUCCESS
        FAILED
        TIMEOUT
        ESCALATED
    }

    RecoveryPlan "1" *--> "*" StepResult
    RecoveryPlan --> RecoveryStrategy
    RecoveryPlanExecutor ..> RecoveryPlan
    RecoveryPlanExecutor ..> StepResult
    RecoveryPlanExecutor ..> PlanResult
}

package "Recovery Manager" {
    class RecoveryManager {
        + strategy_registry : StrategyRegistry
        + plan_executor : RecoveryPlanExecutor
        + recovery_port : RecoveryPort
        + event_bus : EventBus
        + active_plan : RecoveryPlan | None
        + pending_queue : list[FailureReport]
        + active_strategy : str | None
        + active_step : tuple[int, str] | None
        + last_recovery_result : PlanResult | None
        + recovery_count : int
        + recovery_success_rate : float
        + on_failure_confirmed(report : FailureReport) : void
        + on_recovery_timeout() : void
        + on_safety_veto_during_recovery() : void
        - select_and_execute(report : FailureReport) : PlanResult
        - select_strategy(report : FailureReport) : RecoveryStrategy
        - escalate(report : FailureReport) : void
        - queue_recovery(report : FailureReport) : void
        + inject_recovery_scenario(strategy_name : str, step_fail_at : int | None) : Result
        + simulate_strategy_timeout(strategy_name : str) : Result
    }

    RecoveryManager *--> StrategyRegistry
    RecoveryManager *--> RecoveryPlanExecutor
    RecoveryManager --> RecoveryPort
    RecoveryManager --> EventBus
    RecoveryManager ..> RecoveryPlan : creates
    RecoveryManager ..> PlanResult : produces
}

package "Ports" {
    interface RecoveryPort {
        + send_command(command : str, params : dict) : Result
        + query_health(indicator : str) : float
        + reset_hardware(component : str) : Result
        + get_system_snapshot() : dict
    }
}

RecoveryManager --> StrategyRegistry : selects
RecoveryManager --> RecoveryPlanExecutor : delegates
RecoveryPlanExecutor --> RecoveryPort : calls
RecoveryManager --> EventBus : publishes

@enduml
```

## Relations entre classes

| Classe | Stéréotype | Responsabilité |
|---|---|---|
| `RecoveryManager` | `Facade` | Point d'entrée : reçoit les failure_confirmed, sélectionne la stratégie, exécute le plan |
| `RecoveryStrategy` | `Value Object` | Stratégie de reprise avec étapes, timeout, fallback |
| `RecoveryStep` | `Value Object` | Étape atomique avec action, condition de succès, rollback |
| `StrategyRegistry` | `Repository` | Catalogue des stratégies (built-in puis adapter) |
| `RecoveryPlan` | `Entity` | Instance en cours d'exécution d'une stratégie |
| `RecoveryPlanExecutor` | `Service` | Exécute les étapes séquentiellement avec timeout et rollback |
| `RecoveryPort` | `Interface` | Port hexagonal — isolé pour le replay et le test |
| `EventBus` | `Interface` | Bus asynchrone pour les événements de recovery |

## Design patterns

- **Facade** : `RecoveryManager` masque la sélection, l'exécution et la file d'attente
- **Repository** : `StrategyRegistry` centralise les stratégies (first-match wins)
- **Command** : `RecoveryStep` encapsule une action avec rollback optionnel
- **Strategy** : La sélection se fait par watchdog → source → fallback
- **Hexagonal Port** : `RecoveryPort` permet le replay en isolation (simulation)

## Flux d'exécution d'une recovery

```
EventBus reçoit "failure_confirmed"
    ↓
RecoveryManager.on_failure_confirmed(report)
    ↓
StrategyRegistry.select(report)
    ├── SEL-1: land_immediately sélectionné → skip S9 DIAGNOSING → direct S8→S10
    ├── SEL-2: battery < 10% → land_immediately forcé
    └── SEL-3: stratégie normale sélectionnée
    ↓
RecoveryPlan créé → RecoveryPlanExecutor.execute_plan()
    ↓
Pour chaque étape :
    RecoveryPlanExecutor.execute_step()
        ├── succès dans timeout → RecoveryPlan.advance()
        ├── échec non-critical → rollback → étape suivante
        └── échec critical → stratégie failed → fallback ou escalation
    ↓
Résultat :
    ├── SUCCESS → EventBus.emit("recovery_success") → S10 → S4 NAVIGATING
    └── FAILED/ESCALATED → EventBus.emit("recovery_failed") → S10 → S11 ESCALATED → S5 LANDING
```

## Stratégies built-in

| Stratégie | Déclencheur | Étapes | Fallback |
|---|---|---|---|---|
| `recover_imu` | wd_imu_stream | 2 | land_immediately |
| `recover_comms_ros` | wd_ros2_heartbeat | 2 | land_immediately |
| `recover_comms_px4` | wd_px4_heartbeat | 2 | land_immediately |
| `recover_action` | wd_action_timeout | 2 | land_immediately |
| `recover_slam` | wd_slam_confidence | 2 | land_immediately |
| `land_immediately` | ANY (fallback) | 2 | null (terminal) |

## Règles de concurrence

- REC-1 : Un seul plan actif à la fois. Même watchdog → escalation immédiate.
  Watchdog différent → file d'attente (max 1).
- REC-2 : Recovery s'exécute dans un thread séparé (Recovery Worker).
  Le main loop continue la surveillance safety.
- REC-3 : Un veto safety pendant recovery → abort → S11 ESCALATED.

## Contrainte de timing

Le chemin S7 → S10 → S4 (ou S7 → S11) doit s'exécuter en ≤ 25% du temps
avant condition mission-critical (provisional : 10s absolu pour la démo).
