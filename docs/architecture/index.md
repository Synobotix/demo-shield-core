---
ID: DOC-ARCH-001
Revision: 1.0
Status: Approuvé
Author: Rémi Boivin
Approved by: Rémi Boivin (Architect)
Last modified: 2026-05-26
---

# Architecture — Shield Core

Shield Core is a **demonstration platform** for robotic engineering.
It does not demonstrate a product. It demonstrates a **system approach**:
orchestration, diagnostics, failure recovery, runtime observability.

This directory contains the complete architectural documentation.

## Founding Principle

> A senior engineer must be able to mentally reconstruct the system
> without reading a single line of code.

## Architecture Document Structure

| Document | Content |
|---|---|---|
| `hexagonal-architecture.md` | Hexagonal architecture — ports, adapters, dependencies |
| `domain-boundaries.md` | Bounded contexts and their responsibilities |
| `runtime-model.md` | Runtime model, threading, timing, queues |
| `c4/` | C4 diagrams (context → containers → components → code) |
| `specs/` | NLSpecs: formal specifications of critical components |
| `adr/` | Architecture Decision Records |

## Architectural Summary

```mermaid
graph TB
    subgraph Application["Application (coordination)"]
        OR[Orchestrator]
    end
    subgraph Domain["Domaine (logique métier)"]
        MS[Mission / State Machine]
        RV[Recovery Manager]
        SF[Safety Monitor]
        DG[Diagnostics Engine]
        PL[Policy Engine]
        MET[Metrics Collector]
    end
    subgraph Adapters["Adaptateurs (infrastructure)"]
        R2[ROS 2 Bridge]
        PX[PX4 Adapter]
        SIM[Simulation Bridge]
        MQ[MQTT Exporter]
    end

    Application --> Domain
    Domain --> Adapters
```

## Architectural Invariant Constraints

1. **The domain never depends on ROS 2** — dependencies point inward
2. **All inter-module communication goes through explicit ports**
3. **Adapters are interchangeable** — simulation ≡ real by contract
4. **System state is always observable** — no black boxes
5. **Every state transition is traced** — replayability is a first-class requirement

## Why This Architecture?

This architecture exists to guarantee:

- **Testability**: the domain is testable without ROS, without PX4, without a simulator
- **Replaceability**: ROS 2 can be swapped for gRPC without touching the domain
- **Observability**: every input and output port is instrumented
- **Determinism**: recovery paths are explicitly modeled, not improvised

## Navigation

- [System Vision](../vision/index.md)
- [Hexagonal Architecture](hexagonal-architecture.md)
- [Business Domains](domain-boundaries.md)
- [Runtime Model](runtime-model.md)
- [C4 Diagrams](c4/) — L1 (context), L2 (containers), L3 (components), L4 (code)
- [Component Specifications](specs/) — NLSpecs (Safety Monitor, Failure Detection, MSM, Recovery)
- [Architecture Decisions](adr/)

---

## Change History

| Rev | Date | Author | Description |
|-----|------|--------|-------------|
| 1.0 | 2026-05-26 | Rémi Boivin | Initial creation — complete architecture |
