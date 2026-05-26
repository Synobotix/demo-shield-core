---
ID: DOC-VIS-003
Revision: 1.0
Status: Approved
Author: Rémi Boivin
Approved by: Rémi Boivin (Architect)
Last modified: 2026-05-26
---

# System Philosophy

## Fundamental principles

### 1. The domain depends on nothing

All business logic (state transitions, safety rules, recovery strategies) lives in a **pure domain**, with no dependency on ROS, PX4, middleware, or databases. This is the condition for a robotic system to be testable without hardware.

### 2. Adapters are interchangeable

All external infrastructure (ROS 2, PX4, simulator, storage) is connected via a port. Changing middleware does not change a single line of business logic. Simulation and real are interchangeable via interface contract.

### 3. State is always observable

No black boxes. Each module exposes its state, its metrics, its decisions. Observability is not a feature — it is a system property.

### 4. Recovery is modeled, not improvised

Every known failure mode has a documented recovery strategy. Recovery is not an exception handler in code — it is a state in the state machine, with guards, preconditions, and postconditions.

### 5. Safety is non-negotiable

Safety has the final say on every command. No other context can override a safety veto. Safety conditions are built into the architecture, not added after the fact.

### 6. Reproducibility is a first-class requirement

Every state transition, every recovery decision, every metric is traced and replayable. A simulation scenario must be replayable identically to validate a change.

## Architectural consequences

- **No ROS in the domain** — even for a "simple" coordinate conversion
- **No PX4 import** in business logic
- **All inter-module communication** goes through explicit ports
- **Queues** have documented saturation policies
- **Accepted exceptions** (Metrics Collector / Prometheus) are documented with their reassessment condition

## Engineering style

- Simplicity trumps completeness. A documented limitation is better than uncontrolled complexity.
- We do not speculate on what does not exist. Decisions are made when information is available.
- The code is not yet written. The architecture is an intention, not a description.
