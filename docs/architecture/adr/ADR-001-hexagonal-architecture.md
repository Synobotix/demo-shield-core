---
ID: DOC-ADR-001
Revision: 1.0
Status: Approved
Author: Rémi Boivin
Approved by: Rémi Boivin (Architect)
Date: 2026-05-26
---

# ADR-001: Hexagonal Architecture

**Statut:** Approved — implementation conditioned on NLSpec validation (Draft)  
**Décideur:** Rémi Boivin  

## Context

Shield Core is an autonomous robotic demonstration platform. The system must be testable without hardware, adaptable to different middlewares (ROS 2, gRPC), and maintainable by a small team.

## Decision

Adopt a **hexagonal architecture (ports/adapters)** with:
- A pure **core domain**, with no dependency on infrastructure
- An **Application** coordination layer, with no business logic
- Interchangeable **adapters** that implement the domain ports

## Consequences

**Positive:**
- Testability: the domain can be tested without ROS, without PX4, without a simulator
- Interchangeability: replacing ROS 2 with gRPC only affects one adapter
- Isolation: business rules are not contaminated by technical details

**Negative:**
- Higher initial complexity than a monolithic architecture
- Requires strict dependency discipline (the domain must never import an adapter)

## Alternatives Considered

| Alternative | Reason for rejection |
|-------------|----------------------|
| ROS-native architecture (tied to middleware) | Cannot test without ROS — violates the testability criterion |
| Classic layered architecture | Risk of dependency leakage between layers |

## References

- `docs/architecture/hexagonal-architecture.md`
- `docs/architecture/domain-boundaries.md`
- `docs/architecture/c4/L2-containers.md`
