---
ID: DOC-GOV-006
Revision: 1.0
Status: Draft
Author: Rémi Boivin
Approved by: (pending architectural review)
Last modified: 2026-05-26
---

# Authority & Veto Map

## Authority hierarchy

```
$governance > $architect-security > $architect > $security > $qa > $review
$planner (scope) — no veto
$preflight (gate) — no veto
$triage (routing) — no veto
$coder (execution) — no veto
```

## Skill roles

| Skill | Protects | Can veto? |
|-------|----------|-----------|
| `$governance` | Constitutional law, invariants, policy, migration | Yes |
| `$architect-security` | Combined structural + security risk | Yes |
| `$architect` | Boundaries, system shape, blast radius | Yes |
| `$security` | Auth, secrets, dependencies, network exposure | Yes |
| `$qa` | Acceptance criteria, regression confidence | Yes |
| `$review` | Scope discipline, atomicity, traceability | Yes |
| `$planner` | Feature contract (STATE) | No |
| `$preflight` | Execution readiness | No |
| `$triage` | Request classification, flow selection | No |
| `$coder` | Production code writing | No |

## Veto semantics

- A veto **blocks** execution until the issue is resolved
- Vetoes can be overridden only by higher-authority skills
- `$governance` vetoes cannot be overridden by any other skill
- `$preflight` does not veto but **blocks** — the difference is semantic (preflight checks conditions, it does not make judgement calls)

## Veto override chains

| Veto by | Can be overridden by |
|---------|---------------------|
| `$review` | `$qa` (if scope/process issue is QA-validated) |
| `$qa` | `$architect` (if acceptance criteria are architecturally validated) |
| `$security` | `$architect-security` or `$governance` |
| `$architect` | `$architect-security` or `$governance` |
| `$architect-security` | `$governance` only |
| `$governance` | No one — constitutional |

## Conflict resolution

When two skills disagree:

1. Higher authority wins (per hierarchy above)
2. If equal authority and contradictory: escalate to `$governance`
3. If `$governance` cannot resolve: escalate to human architect

## Execution flow requirements by skill involvement

| Skills in flow | ADR needed? | Preflight needed? | Release needed? |
|----------------|-------------|-------------------|-----------------|
| triage + planner + coder + review | No | Yes | No |
| + architect | Yes | Yes | Yes |
| + security | Yes | Yes | Yes |
| + architect-security | Yes | Yes | Yes |
| + governance | Yes | Yes | Yes |

---

## Change History

| Rev | Date | Author | Description |
|-----|------|--------|-------------|
| 1.0 | 2026-05-26 | Rémi Boivin | Initial authority map |
