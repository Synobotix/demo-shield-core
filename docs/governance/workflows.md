---
ID: DOC-GOV-004
Revision: 1.0
Status: Draft
Author: Rémi Boivin
Approved by: (pending architectural review)
Last modified: 2026-05-26
---

# Execution Workflows

## Standard feature

```
                    ┌─────────┐
                    │ $triage │
                    └────┬────┘
                         ▼
                    ┌──────────┐
                    │ $planner │
                    │ (STATE)  │
                    └────┬────┘
                         ▼
                    ┌────────────┐
                    │ $preflight │
                    └────┬───────┘
                         ▼
                    ┌─────────┐
                    │ $coder  │
                    └────┬────┘
                         ▼
                    ┌──────┐
                    │ $qa  │
                    └──┬───┘
                       ▼
                    ┌─────────┐
                    │ $review │
                    └────┬────┘
                         ▼
                    ┌───────┐
                    │ $doc  │
                    └───┬───┘
                        ▼
                    ┌──────────┐
                    │ $release │
                    └──────────┘
```

## Bug fix

```
triage → planner → preflight → coder → qa → review
```

Skips `$doc` and `$release` unless the bug fix changes behaviour, config, or API.

## Structural change

```
governance? → triage → planner → architect → adr → preflight → coder → qa → review → doc → release
```

`$governance` is consulted first if the change touches constitutional or invariant surfaces.

## Security-sensitive change

```
governance? → triage → planner → architect-security → adr → preflight → coder → security → qa → review → doc → release
```

Requires both `$architect` and `$security` gates. The `$architect-security` skill handles combined structural + security review.

## Gate sequencing rules

1. Preflight must occur after planning and after all upstream gates
2. ADR must be satisfied before preflight
3. QA must pass before review
4. Review must pass before doc
5. Release must be the final gate before merge

## Drift handling

If at any point during execution the scope expands, blast radius grows, or plan assumptions become invalid:

1. **STOP** all work immediately
2. Return to `$planner`
3. Update `STATE.<slug>.md`
4. Satisfy any newly required gates
5. Re-run `$preflight` before resuming

---

## Change History

| Rev | Date | Author | Description |
|-----|------|--------|-------------|
| 1.0 | 2026-05-26 | Rémi Boivin | Initial workflow documentation |
