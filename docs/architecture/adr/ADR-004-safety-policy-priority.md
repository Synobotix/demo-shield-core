---
ID: DOC-ADR-004
Revision: 1.0
Status: Approved
Author: Rémi Boivin
Approved by: Rémi Boivin (Architect)
Date: 2026-05-26
---

# ADR-004: Safety > Policy — Rule Priority

**Statut:** Approved — implementation conditioned on NLSpec validation (Draft)  
**Décideur:** Rémi Boivin  

## Context

The system has two rule mechanisms: Safety (safety conditions) and Policy (configurable business rules). Both can evaluate constraints on the same parameters (altitude, speed, battery).

## Decision

**Safety takes precedence over Policy:**
- Safety conditions are built-in, not suppressible
- A Safety rule can permanently BLOCK a command
- Policy can only WARN (except explicit BLOCK rule)
- Policy cannot disable a Safety condition

## Rationale

Safety cannot be disabled by a business rule. In a drone context, a Safety condition (max altitude, min battery) must always apply, regardless of the Policy configuration.

## Consequences

**Positive:**
- Safety guarantee: Safety conditions are non-overridable
- Clear separation: Safety = protection mechanisms, Policy = business configuration

**Negative:**
- Policy cannot relax a Safety rule (even in expert mode)

## References

- `docs/architecture/domain-boundaries.md` (Boundary with Safety section)
- `docs/architecture/runtime-model.md`
