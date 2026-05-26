---
ID: DOC-ARCH-011
Revision: 1.0
Status: Draft
Author: Rémi Boivin
Approved by: (pending architectural review)
Last modified: 2026-05-26
---

# Glossary

| Term | Definition |
|-------|------------|
| **Adaptateur** (Adapter) | Implementation of a domain port connecting the system to an external infrastructure (ROS 2, PX4, simulation). |
| **ADR** | Architecture Decision Record — record of an architectural decision with context, consequences, and alternatives. |
| **Application (couche)** | Coordination layer with no business logic. Orchestrates calls between the domain and ports. |
| **Bounded Context** | Coherent boundary (DDD) with its own entities, invariants, and language. |
| **C4 Model** | Architectural documentation model at 4 levels: Context, Containers, Components, Code. |
| **Conteneur** (Container) | Deployable block (process, service) in the C4 model — not a Docker container. |
| **Domaine** (Domain) | Pure business core layer, with no technical dependencies. Contains entities, rules, and invariants. |
| **Event Bus** | Asynchronous communication system between modules. Assumed SPOF in this version. |
| **Failure Detector** | Module that detects and confirms failures via 3 states: ANOMALY → DEGRADED → CONFIRMED. |
| **Guards** | Preconditions that must be verified to allow a state transition. |
| **Invariant** | System property that must always be true, regardless of the operation. |
| **Mission State Machine** | Formal 12-state machine defining the mission lifecycle. |
| **NLSpec** | Natural Language Specification — normative behavioral specification in natural language. |
| **Orchestrator** | Application layer container that coordinates scenario execution. |
| **Platform (terme obsolète)** | Former name of the Application layer in C4 L2. Replaced by Application for alignment with hexagonal architecture. |
| **Policy** | Configurable business rules (max altitude, max speed, no-fly zones). Priority lower than Safety. |
| **Port** | Abstract interface defined by the domain, implemented by adapters. |
| **Recovery Manager** | Module that selects and executes recovery strategies after failure. |
| **Safety** | Built-in safety mechanism with definitive veto. Maximum priority over any command. |
| **Safety Veto** | Cancellation of a command because it violates a safety condition. |
| **SPOF** | Single Point of Failure. |
| **State Machine** | Formal state machine managing mission transitions. |
| **Watchdog** | Guard timer that triggers an action if an operation exceeds a given deadline. |
