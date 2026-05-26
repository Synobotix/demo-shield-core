---
ID: DOC-ADR-003
Revision: 1.0
Status: Approved
Author: Rémi Boivin
Approved by: Rémi Boivin (Architect)
Date: 2026-05-26
---

# ADR-003: Event Bus as Accepted SPOF

**Statut:** Approved — implementation conditioned on NLSpec validation (Draft)  
**Décideur:** Rémi Boivin  

## Context

The Event Bus is the central nervous system of Shield Core: all inter-module communication passes through it. An Event Bus failure causes a complete system shutdown.

## Decision

Accept the **Event Bus SPOF** for the demonstration scope. In case of failure, the system enters emergency landing. Recovery after restart is not automated.

## Rationale

- Simplicity trumps resilience for a demo
- A redundant Event Bus adds complexity without demonstrable value
- The heartbeat and watchdog mechanism can detect the failure
- This limitation is documented, not hidden

## Consequences

**Positive:**
- Simple, predictable architecture
- No replication or consensus complexity

**Negative:**
- Fatal failure: if the Event Bus goes down, the mission is lost
- Requires an external watchdog for detection

## References

- `docs/architecture/runtime-model.md` (Known Limitations section — Event Bus SPOF)
