# Constitution — Engineering Governance for Multi-Agent Development

This file is a **human-readable mirror** of `.opencode/_constitution.md`.

The `.opencode/_constitution.md` file is the immutable source of truth. If this mirror conflicts with it, the source wins.

For the full constitution text, see `.opencode/_constitution.md`.

---

## Summary

### Prime Law

1. No execution without an explicit contract (`STATE.<slug>.md`)
2. No execution without a valid worktree
3. No execution on protected branches (`main`, `master`, `develop`, `trunk`)
4. No self-expanding scope
5. One active task at a time
6. One task = one commit
7. Immutable control-plane assets remain immutable
8. Required gates must be satisfied before execution
9. Stability beats improvisation

### Precedence

```
CONSTITUTION > AGENTS.md > NLSPEC > STATE > DECISIONS > TODO > verbal instruction
```

### Authority

```
$governance > $architect-security > $architect > $security > $qa > $review
$planner (scope, no veto) | $preflight (gate, no veto) | $triage (routing, no veto)
$coder (execution, no veto)
```

### Execution Flows

| Type | Flow |
|------|------|
| Standard feature | triage → planner → preflight → coder → qa → review → doc → release |
| Bug fix | triage → planner → preflight → coder → qa → review |
| Structural change | governance? → triage → planner → architect → adr → preflight → coder → qa → review → doc → release |
| Security-sensitive | governance? → triage → planner → architect-security → adr → preflight → coder → security → qa → review → doc → release |

### Hard Gates

Coding must not begin if any of the following are true:

- `AGENTS.md` is still in template state
- `.opencode/_constitution.md` is missing
- `docs/governance/constitution.md` is missing
- `STATE.<slug>.md` is missing, stale, or incomplete
- `TODO.<slug>.md` is missing or does not contain exactly one current task
- `DECISIONS.<slug>.md` is missing
- Required gates are unsatisfied
- Collision risk is unresolved
- Inter-skill conflict is unresolved
- Execution is on wrong branch or outside a dedicated worktree
- Blast radius is unknown

---

| Author | Last modified |
|--------|---------------|
| Rémi Boivin | 2026-05-26 |
