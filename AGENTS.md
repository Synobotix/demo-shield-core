# AGENTS — Skill Routing & Repository Configuration

## Skill Routing

| Task type | Entry skill | Flow |
|-----------|------------|------|
| New feature | `$triage` | triage → planner → preflight → coder → qa → review → doc → release |
| Bug fix | `$triage` | triage → planner → preflight → coder → qa → review |
| Structural change | `$governance` → `$triage` | governance? → triage → planner → architect → adr → preflight → coder → qa → review → doc → release |
| Security-sensitive | `$governance` → `$triage` | governance? → triage → planner → architect-security → adr → preflight → coder → security → qa → review → doc → release |

## Authority & Veto

```
$governance > $architect-security > $architect > $security > $qa > $review
$planner (scope) | $preflight (gate) | $triage (routing) — no veto
$coder — execution only, no veto
```

## Invariants

| ID | Description |
|----|-------------|
| I-01 | Contracts are additive only — no breaking changes |
| I-02 | Trust boundaries must be explicit |
| I-03 | Operations must be deterministic |

## Forbidden areas (require `$architect` approval)

- Config files: `AGENTS.md`, `AGENTS.override.md`, `.opencode/`
- Port interfaces: `ICommandPort`, `ILLMPort`, etc.
- Pipeline definitions
- Schema / state file format

## Hard gates

- No `STATE.<slug>.md` → no coding
- No dedicated worktree → no coding
- No constitution mirror → no coding
- Unsatisfied required gates → no coding
- Unknown blast radius → no coding
