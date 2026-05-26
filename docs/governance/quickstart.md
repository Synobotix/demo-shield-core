---
ID: DOC-GOV-002
Revision: 1.0
Status: Draft
Author: Rémi Boivin
Approved by: (pending architectural review)
Last modified: 2026-05-26
---

# Governance Quickstart

The shortest valid path to work safely on Shield Core.

## Prerequisites

- `AGENTS.md` and `AGENTS.override.md` present and initialized
- `.opencode/_constitution.md` present
- `docs/governance/constitution.md` present (mirror)

## Workflow

### New feature

```
$triage → $planner → $preflight → $coder → $qa → $review → $doc → $release
```

### Bug fix

```
$triage → $planner → $preflight → $coder → $qa → $review
```

## Before coding

1. Create `STATE.<slug>.md` (via `$planner`)
2. Copy working artifacts:
   ```
   cp .opencode/_TODO.md TODO.<slug>.md
   cp .opencode/_DECISIONS.md DECISIONS.<slug>.md
   ```
3. Run `$preflight` — verify it PASSes
4. Start coding

## While coding

- Stay inside Allowed Areas defined in STATE
- Log decisions in `DECISIONS.<slug>.md`
- One task = one commit
- If scope expands → STOP → return to `$planner`

## After coding

1. `$qa` — validate acceptance criteria
2. `$review` — process integrity check
3. `$doc` — sync documentation
4. `$release` — final readiness gate

## Key rules

| Rule | Description |
|------|-------------|
| No STATE | No coding |
| One active task | Only one task in TODO at a time |
| One commit per task | Commit immediately after completion |
| Format | `type(scope): description` |
| Scope discipline | Anything not in STATE is out of scope |

---

## Change History

| Rev | Date | Author | Description |
|-----|------|--------|-------------|
| 1.0 | 2026-05-26 | Rémi Boivin | Initial quickstart |
