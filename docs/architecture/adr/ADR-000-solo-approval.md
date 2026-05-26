---
ID: DOC-ADR-000
Revision: 1.0
Status: Approved
Author: Rémi Boivin
Approved by: Rémi Boivin (Architect)
Date: 2026-05-26
---

# ADR-000: Solo Approval Derogation

**Statut:** Approved  
**Décideur:** Rémi Boivin (Architect)  

## Context

The Shield Core project is currently run solo (single contributor: Rémi Boivin). ISO 10013 §7.4.1 recommends that document approval be independent of document authorship. This separation is structurally impossible in a one-person team.

## Decision

Accept that the author and approver are the same person for the duration of the solo project.

**Lifting conditions:** As soon as a second architect or technical reviewer is added to the project, the author/approver separation becomes mandatory.

## Rationale

- The author/approver separation is a recommendation, not an absolute requirement in ISO 10013:2001
- The review process (review-process.md) compensates with L1-L4 review levels and explicit checklists
- Traceability via ADR and Change History ensures decisions are documented
- Documents are versioned in git: the commit history provides an independent audit trail

## Consequences

**Positive:**
- No blockage on document progress
- Lightweight process adapted to the architecture phase

**Negative:**
- Risk of single-observer bias (only one perspective on decisions)
- Formal non-compliance if an auditor requires strict separation

## References

- `docs/governance/review-process.md`
- `docs/index.md` (Quality Manual N1, §5 Responsibilities)

---

## Change History

| Rev | Date | Author | Description |
|-----|------|--------|-------------|
| 1.0 | 2026-05-26 | Rémi Boivin | Creation — solo approval derogation |
