---
ID: DOC-ADR-000
Revision: 1.0
Status: Approved
Author: Rémi Boivin
Approved by: Rémi Boivin (Architect)
Last modified: 2026-05-26
---

# Architecture Decision Records

This directory contains the Architecture Decision Records (ADRs) for the Shield Core project.

| ID | Title | Statut | Date |
|----|-------|--------|------|
| [ADR-000](ADR-000-solo-approval.md) | Solo Approval Derogation | Approved | 2026-05-26 |
| [ADR-001](ADR-001-hexagonal-architecture.md) | Hexagonal Architecture | Approved | 2026-05-26 |
| [ADR-002](ADR-002-metrics-collector-prometheus.md) | Metrics Collector with Prometheus in the Domain | Approved | 2026-05-26 |
| [ADR-003](ADR-003-event-bus-spof.md) | Event Bus as Accepted SPOF | Approved | 2026-05-26 |
| [ADR-004](ADR-004-safety-policy-priority.md) | Safety > Policy — Rule Priority | Approved | 2026-05-26 |

## Rules

- An ADR is immutable once approved
- To modify a decision, create a new ADR that references and supersedes the previous one
- Each ADR must list its references to the relevant architectural documents

---

## Change History

| Rev | Date | Author | Description |
|-----|------|--------|-------------|
| 1.0 | 2026-05-26 | Rémi Boivin | Initial creation — 5 ADRs |
