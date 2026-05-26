---
ID: DOC-ADR-002
Revision: 1.0
Status: Approved
Author: Rémi Boivin
Approved by: Rémi Boivin (Architect)
Date: 2026-05-26
---

# ADR-002: Metrics Collector with Prometheus in the Domain

**Statut:** Approved — implementation conditioned on NLSpec validation (Draft)  
**Décideur:** Rémi Boivin  

## Context

The Metrics Collector must aggregate runtime metrics (latency, frequency, queue depth) and export them. Prometheus is the chosen observability solution.

## Decision

Place the **Metrics Collector in the domain**, with a direct dependency on the Prometheus client library.

**Reevaluation condition:** if a second export backend is added (OTLP, DataDog, etc.), a `MetricsExportPort` will be created and the Prometheus export will become an adapter.

## Rationale

The aggregation logic (percentiles, counters, time series) is purely business. The Prometheus export is a technical detail. For the demo scope, the coupling is acceptable because Prometheus is an observability standard, not a business middleware.

## Consequences

**Positive:**
- Aggregation logic in the domain, accessible to all modules
- Quick start without additional abstraction

**Negative:**
- Coupling to Prometheus: impossible to change backend without modifying the domain
- Deviation from strict hexagonal principle

## Alternatives Considered

| Alternative | Reason for rejection |
|-------------|----------------------|
| Port + adapter right now | Premature abstraction — only one backend for the demo scope |
| Export outside the domain (pure adapter) | Loss of business aggregation logic |

## References

- `docs/architecture/hexagonal-architecture.md` (Metrics Collector section)
- `docs/architecture/domain-boundaries.md` (METRICS context)
