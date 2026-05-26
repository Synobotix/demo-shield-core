---
ID: DOC-GOV-001
Revision: 1.0
Status: Approved
Author: Rémi Boivin
Approved by: Rémi Boivin (Architect)
Last modified: 2026-05-26
---

# Review Process

## Document Review Levels

| Level | Scope | Required Approver | Effort |
|-------|-------|-------------------|--------|
| L1 — Doc fix | Typo, clarification, formatting | Self | < 15 min |
| L2 — Standard change | New page, content update | Peer | < 1 h |
| L3 — Structural change | New section, nav change, diagram update | Architect + Peer | < 2 h |
| L4 — Architecture decision | ADR, invariant change, dependency | Architect + Peer | < 3 h |

## Review Checklist

- [ ] Content is accurate and reflects current design
- [ ] No dead links (verify with `mkdocs build --strict`)
- [ ] Diagrams are up to date (C4 levels consistent)
- [ ] Document control header is filled (ID, revision, status)
- [ ] Language: English or French as appropriate
- [ ] No CrewGate references remain in Shield Core documents

## Roles

| Role | Responsibility |
|------|----------------|
| Author | Writes or modifies the document |
| Peer reviewer | Validates technical accuracy |
| Architect | Validates architectural consistency and ADR decisions |

## RACI Matrix by Document Type

| Document Type | Author (R) | Reviewer (R) | Approver (A) | Consulted (C) | Informed (I) |
|---------------|------------|--------------|--------------|--------------|-------------|
| ADR | Architect | Peer reviewer | Architect | — | Team |
| NLSpec | Architect | Peer reviewer | Architect | — | Team |
| C4 diagram | Architect | Peer reviewer | Architect | — | Team |
| Architecture doc | Architect | Peer reviewer | Architect | — | Team |
| User guide | Author | Peer reviewer | Architect | — | Operator |
| Standards/Policy | Architect | Peer reviewer | Architect | — | Team |
| Vision | Architect | — | Architect | — | Team |

R = Responsible / A = Accountable / C = Consulted / I = Informed

---

## Change History

| Rev | Date | Author | Description |
|-----|------|--------|-------------|
| 1.0 | 2026-05-26 | Rémi Boivin | Initial creation |
