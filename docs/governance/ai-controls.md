---
ID: DOC-GOV-009
Revision: 1.0
Status: Draft
Author: Rémi Boivin
Approved by: (pending architectural review)
Last modified: 2026-05-26
---

# AI Controls — Supplementary ISO 42001:2023 Coverage

This document covers the remaining ISO 42001:2023 Annex A controls not addressed in the core AI policy.

## A.6 AI Impact Assessment

Shield Core uses AI (OpenCode) exclusively as a **development tool**, not as a component of the production drone system. The impact of AI on safety-critical functions is therefore indirect.

| Factor | Assessment |
|--------|-----------|
| Direct safety impact | None — AI does not control the drone |
| Indirect impact | AI-generated code may contain defects, caught by `$qa` and `$review` gates |
| Bias impact | Low — AI assists code generation, not decision-making |
| Third-party impact | None — no external users affected by AI outputs |

**Conclusion:** No formal AI impact assessment required beyond this declaration. Re-evaluated quarterly.

## A.14 AI System User Communication

Developers using OpenCode are informed of AI system capabilities via:
- `docs/engineering/tooling/opencode/` — user documentation
- `AGENTS.md` — skill routing and capabilities
- `docs/governance/ai-policy.md` — AI usage policy

No external user communication required (internal development tool only).

## A.15 AI System User Training

Developers should be familiar with:
- OpenCode governance skills and veto hierarchy (`AGENTS.md`)
- AI risk awareness (hallucination, bias, prompt injection) — see `ai-policy.md` §4
- The review process (`docs/governance/review-process.md`)

Training is self-serve via documentation. Formal training TBD when the team expands beyond 1 person.

## A.16 AI System Procurement

| Decision | Status |
|----------|--------|
| LLM provider | OpenCode AI (big-pickle) |
| Contract / DPA | Covered by OpenCode terms of service |
| Data usage terms | Prompts are NOT used for model training — confirmed by OpenCode policy |
| Cost model | N/A — development tooling cost is negligible at current scale |

No action required — provider is OpenCode.

## A.21 AI System Decommissioning

When Shield Core development concludes:
1. All `.opencode/` configuration is archived
2. `AGENTS.md` and `AGENTS.override.md` are preserved in the final commit
3. No runtime AI service depends on this configuration
4. Any prompts or outputs remain in the git history (no deletion needed — no PII was stored)

## A.22 Supplier Management

| Supplier | Service | Contract | DPA | Status |
|----------|---------|----------|-----|--------|
| OpenCode AI | OpenCode agent | OpenCode terms | Covered | Active |

**Requirement:** Verify periodically that OpenCode terms still guarantee prompts are NOT used for model training and NOT retained beyond the session.

## A.23 AI System Operations

OpenCode runs in the developer's local environment. No server-side AI operations are required. Runtime monitoring consists of:
- `$preflight` readiness checks
- `$qa` acceptance validation
- `$review` process integrity
- Periodic health checks via Sentrux (architectural quality)

---

## Change History

| Rev | Date | Author | Description |
|-----|------|--------|-------------|
| 1.0 | 2026-05-26 | Rémi Boivin | Initial supplementary controls |
