---
ID: DOC-GOV-003
Revision: 1.0
Status: Draft
Author: Rémi Boivin
Approved by: (pending architectural review)
Last modified: 2026-05-26
---

# Change Level Classification

Every change to the repository must be classified into one of three levels.

## Level 1 — Local low-risk

| Criteria | Description |
|----------|-------------|
| Scope | Single file, non-structural |
| Example | Typo fix, comment update, formatting |
| Gates | Self-review |
| Config impact | Cosmetic only (comment typo) |
| Flow | None required — commit directly |

## Level 2 — Bounded standard change

| Criteria | Description |
|----------|-------------|
| Scope | 2-5 files, bounded impact |
| Example | New doc page, bug fix with test, NLSpec update |
| Gates | Peer review |
| Config impact | Metadata only (descriptions, comments) |
| Flow | triage → planner → preflight → coder → qa → review |

## Level 3 — Structural or sensitive

| Criteria | Description |
|----------|-------------|
| Scope | 4+ files, cross-system impact |
| Example | New module, ADR, invariant change, security change |
| Gates | Architect + Peer + ADR (if required) |
| Config impact | Structural config change |
| Flow | governance? → triage → planner → architect(security) → adr → preflight → coder → qa → review → doc → release |

## Classification rules

- If uncertain, choose the higher level
- Config changes are almost always L3 (forbidden areas)
- ADR is mandatory for L3
- L1 is not possible for config changes

## Revert difficulty

| Level | Revert difficulty |
|-------|------------------|
| L1 | `git revert` |
| L2 | `git revert` + possible doc sync |
| L3 | May require state migration or coordination |

---

## Change History

| Rev | Date | Author | Description |
|-----|------|--------|-------------|
| 1.0 | 2026-05-26 | Rémi Boivin | Initial level classification |
