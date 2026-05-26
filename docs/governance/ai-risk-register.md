---
ID: DOC-GOV-007
Revision: 1.0
Status: Draft
Author: Rémi Boivin
Approved by: (pending architectural review)
Last modified: 2026-05-26
---

# AI Risk Register

Maintained during each architectural review. See `docs/governance/ai-policy.md` §4 for the risk assessment methodology.

## Risk entries

| ID | Risk | Likelihood | Impact | Mitigation | Owner | Status | Review date |
|----|------|-----------|--------|------------|-------|--------|-------------|
| AI-R01 | Hallucination — incorrect code | Medium | High | Human review via `$review` / `$qa` | Architect | Open | — |
| AI-R02 | Bias — pattern preference | Low | Medium | Architectural reviews | Architect | Open | — |
| AI-R03 | Prompt injection | Low | High | Security triggers, input sanitisation | Security | Open | — |
| AI-R04 | Data leakage via prompts | Medium | High | Credential policy, prompt review | Maintainer | Open | — |
| AI-R05 | Over-reliance on agent output | Medium | High | Veto hierarchy, L3 human approval | Architect | Open | — |

---

## Change History

| Rev | Date | Author | Description |
|-----|------|--------|-------------|
| 1.0 | 2026-05-26 | Rémi Boivin | Initial risk register |
