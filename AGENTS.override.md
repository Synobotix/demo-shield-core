# AGENTS.override.md

> Project-specific overrides for Shield Core (demo-shield-core).
> See `AGENTS.md` for routing rules, authority, and flow semantics.

## Identity

- **Project**: Shield Core (demo-shield-core)
- **Author/Maintainer**: Rémi Boivin
- **License**: MIT
- **Repository purpose**: Drone safety heartbeat demonstration — hexagonal architecture with Shadow Kalman divergence detection, safety monitoring, state machine, and recovery engine.

## Stack

- Language: C++17
- Build: CMake 3.16+
- Testing: GoogleTest + CTest
- Simulation: Gazebo / PX4 SITL
- Documentation: MkDocs (material theme)

## Architecture Triggers (Shield Core-specific)

In addition to AGENTS.md triggers, `$architect` is required before:

- MSM transition graph changes (add/remove/reorder states or events)
- Safety→Policy evaluation ordering changes
- NLSpec requirement ID changes or additions
- Port interface contract changes (`ISensorPort`, `IControlPort`, `ITelemetryPort`)
- Recovery strategy additions or removals
- Configuration schema changes (`Cupcake` policy interface, threshold definitions)
- Pipeline gate sequence changes (orchestration flow)

## Security Triggers (Shield Core-specific)

In addition to AGENTS.md triggers, `$security` is required before:

- Filesystem isolation boundary changes
- Telemetry format or storage changes
- Sensor data injection or validation logic changes
- Command authentication or authorisation changes
- Failsafe mechanism changes (watchdog timeout, emergency landing path)
- Changes affecting replay determinism or traceability

## Project-Specific Invariants

| ID | Invariant |
| --- | --- |
| I-SC-01 | Safety has the final word on every command — no other context can override a veto |
| I-SC-02 | One recovery cannot interrupt another (recovery queue is serial) |
| I-SC-03 | Diagnostics is read-only — it may read but never command other contexts |
| I-SC-04 | Every state transition is timestamped, traced, and replayable |
| I-SC-05 | The domain never depends on ROS 2 — dependencies point inward |
| I-SC-06 | All inter-module communication goes through explicit ports |
| I-SC-07 | Safety conditions are always evaluated before Policy rules |

## Forbidden Areas (Shield Core-specific)

Require explicit `$architect` approval:

- `src/domain/ports/` — Hexagonal port interfaces (ISensorPort, IControlPort, ITelemetryPort)
- `src/domain/safety/` — Safety evaluation logic (veto authority)
- `src/domain/mission/` — State machine definitions and transitions
- `src/domain/recovery/` — Recovery strategies and escalation paths
- `specs/` — NLSpec behavioural contracts
- `docs/architecture/adr/` — Architecture Decision Records
- `AGENTS.md` / `AGENTS.override.md` — Governance configuration
- `.opencode/` — OpenCode runtime configuration and skills
