---
ID: DOC-VIS-002
Revision: 1.0
Status: Approved
Author: Rémi Boivin
Approved by: Rémi Boivin (Architect)
Last modified: 2026-05-26
---

# Mission — Objective and scope

## Objective

Shield Core is a **demonstration platform** that shows how to design, structure, and validate an autonomous robotic system with a level of rigor worthy of a deeptech. It does not demonstrate a product. It demonstrates **engineering capabilities**:

1. **Hexagonal architecture** — domain isolated from technical frameworks (ROS 2, PX4)
2. **Mission orchestration** — formal state machine, traced transitions
3. **Failure detection and recovery** — documented failure modes, planned recovery
4. **Continuous observability** — diagnostics, metrics, real-time alerts
5. **Reproducibility** — replayable simulation, versioned scenarios
6. **Infrastructure swap** — simulation ≡ real via interface contract

## Scope

| Included | Excluded |
|----------|----------|
| Complete C4 L1→L4 architecture | Production on real drone |
| Mission state machine (12 states) | Aeronautical certification (DO-178C, etc.) |
| Failure detection with confirmation | Real-time operator interface (dashboard) |
| Safety watchdogs and veto | Communication with a real flight controller |
| Recovery strategies (landing, realignment, restart) | Multi-drone fleet management |
| Runtime diagnostics and metrics | Vision or SLAM algorithms |
| Replayable simulation (Gazebo + scenarios) | Containerized deployment (K8s, Docker Compose) |
| Normative documentation (NLSpecs) | Automated CI/CD pipeline |

## Target audience

- **Robotics engineers** wanting to understand a system approach
- **Software architects** evaluating hexagonal structure in robotics
- **External evaluators** verifying documentation maturity

## Reference documents

- [Vision overview](index.md)
- [System philosophy](system-philosophy.md)
- [Reliability principles](reliability-principles.md)
