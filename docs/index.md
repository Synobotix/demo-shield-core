---
ID: DOC-QM-001
Revision: 1.0
Status: Draft
Author: Rémi Boivin
Approved by: Rémi Boivin (Architect)
Last modified: 2026-05-26
---

# Shield Core — Quality Manual (N1)

> Demonstration platform for reliable robotics engineering.

## 1. Scope

Shield Core is a demonstration platform that shows how to design, structure, and validate an autonomous robotic system. It covers:

| Included | Excluded |
|----------|---------|
| Hexagonal architecture, C4 L1→L4 | Production on real drone |
| Mission state machine (12 states) | Aeronautical certification |
| Failure detection + recovery | Real-time operator interface |
| Safety watchdogs + veto | Flight controller communication |
| Replayable simulation (Gazebo) | Fleet management |
| Normative documentation (NLSpecs) | Automated CI/CD pipeline |

Reference: [Mission](vision/mission.md) for the detailed scope.

## 2. Quality Policy

Shield Core commits to the following principles:

1. **Every architectural decision is traced** via ADR — no structural decision is implicit.
2. **Every critical behavior is specified** via NLSpec — no undocumented business logic.
3. **Every specification is testable** — each NLSpec has a traceability matrix to tests.
4. **Every document is controlled** — unique identification, status, revision, approver.
5. **Limits are documented** — no hidden technical debt, no unacknowledged SPOF.

## 3. Quality Objectives

| Objective | Target | Measure |
|-----------|--------|---------|
| NLSpecs approved before implementation | 100% | Status → Approved |
| NLSpec → test coverage | 100% of requirements | Traceability matrix |
| Docs with standard frontmatter | 100% of the corpus | Manual audit |
| ADR for every structural decision | 100% | ADR presence |
| Docs without frontmatter | Zero | Automated audit (planned) |

## 4. Document Map (ISO 10013 Hierarchy)

```mermaid
graph TD
    N1["N1 — Quality Manual<br/>docs/index.md"]
    N2["N2 — System Procedures<br/>governance/review-process.md<br/>engineering/standards.md"]
    N3["N3 — Work Instructions<br/>engineering/tooling/documentation-rules.md<br/>engineering/user-guide/*"]
    N4["N4 — Records<br/>ADR (docs/architecture/adr/)<br/>NLSpecs (docs/architecture/specs/)<br/>Traceability matrix"]

    N1 --> N2
    N2 --> N3
    N3 --> N4
```

## 5. Responsibilities (Simplified RACI)

| Role | Who | Responsibilities |
|------|-----|-----------------|
| **Architect** | Rémi Boivin | ADR, NLSpecs, C4, architecture approval |
| **Author** | Rémi Boivin | Writing, submission to review process |
| **Peer reviewer** | To be filled | Technical validation of documents |

## 6. Document Process

1. **Creation**: every document follows the standard frontmatter (ID, Revision, Status, Author, Approved by)
2. **Review**: according to the levels defined in [review-process.md](governance/review-process.md)
3. **Approval**: L1-L2 self-approval, L3-L4 architect approval
4. **Modification**: any change increments the revision, logged in Change History
5. **Obsolescence**: replaced documents are marked Obsolete, kept in git

## 7. Reference Documents

| Document | Link |
|----------|------|
| Vision | [docs/vision/](vision/index.md) |
| Architecture | [docs/architecture/](architecture/index.md) |
| Standards | [docs/engineering/standards.md](engineering/standards.md) |
| Review process | [docs/governance/review-process.md](governance/review-process.md) |
| Records policy | [docs/governance/records-policy.md](governance/records-policy.md) |
| Documentation rules | [docs/engineering/tooling/documentation-rules.md](engineering/tooling/documentation-rules.md) |

---

| Rev | Date | Author | Description |
|-----|------|--------|-------------|
| 1.0 | 2026-05-26 | Rémi Boivin | Initial creation — ISO 10013 §4.2 structure |
