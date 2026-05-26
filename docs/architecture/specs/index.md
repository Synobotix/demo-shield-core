---
ID: DOC-SPEC-000
Revision: 1.0
Status: Draft
Author: Rémi Boivin
Approved by: (pending NLSpec approval)
Last modified: 2026-05-26
---

# Specifications (NLSpecs)

This folder contains the normative behavioral specifications (NLSpecs) for Shield Core.

| Document | Status | Description |
|----------|--------|-------------|
| [Safety Monitor](safety-monitor.nlspec.md) | Draft | Watchdogs, safety conditions, veto |
| [Failure Detection](failure-detection.nlspec.md) | Draft | Failure detection and confirmation (ANOMALY → DEGRADED → CONFIRMED) |
| [Mission State Machine](mission-state-machine.nlspec.md) | Draft | Formal 12-state state machine |
| [Recovery Strategy](recovery-strategy.nlspec.md) | Draft | Post-failure recovery strategies |
| [Diagnostics Engine](diagnostics-engine.nlspec.md) | Draft | Health indicators, MSM guards, S9 diagnostic, last_known_good_position |
| [Policy Engine](policy-engine.nlspec.md) | Draft | Configurable business rules, evaluation, registry, operator override |

## Notes

- Each NLSpec follows the format: context, invariants, preconditions, postconditions, failure modes
- Requirement IDs (SF-01, FD-01, MSM-01, RS-01, DE-01, PE-01) are defined in each spec and referenced in the traceability matrix
- NLSpecs will transition from Draft to Approved after architectural review

---

## Change History

| Rev | Date | Author | Description |
|-----|------|--------|-------------|
| 1.0 | 2026-05-26 | Rémi Boivin | Initial creation — 6 NLSpecs + matrix |
