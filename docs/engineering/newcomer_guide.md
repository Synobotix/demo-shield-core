---
ID: DOC-ENG-003
Revision: 1.0
Status: Approved
Author: Rémi Boivin
Approved by: Rémi Boivin (Architect)
Last modified: 2026-05-26
---

# Newcomer Guide

This document helps a new contributor get productive without relying on implicit project knowledge.

## What is Shield Core?

Shield Core is a **demonstration platform** for reliable robotic engineering. It shows how to design, structure, and validate an autonomous drone system with hexagonal architecture, formal state machines, failure detection, and recovery strategies.

**Status:** Architecture/design phase. No source code exists yet in `src/`. The documentation corpus (C4 models, NLSpecs, domain boundaries) is the current deliverable.

## Setup

```bash
git clone <repo-url>
cd demo-shield-core
```

No build required — this is a documentation project. Source code scaffolding will be added in a future phase.

## Project structure

```
docs/
├── index.md                 # Root entry point
├── vision/                  # Mission, philosophy, reliability principles
├── architecture/            # System design
│   ├── index.md
│   ├── hexagonal-architecture.md
│   ├── domain-boundaries.md
│   ├── runtime-model.md
│   ├── c4/                  # C4 model diagrams (L1 → L4)
│   └── specs/               # NLSpecs (normative specifications)
└── engineering/             # Engineering conventions, tooling, user guide
    ├── standards.md
    ├── newcomer_guide.md    # (this file)
    └── user-guide/          # Demo scenarios, CLI, simulation
```

## Reading path

1. `docs/vision/index.md` — project identity and scope
2. `docs/architecture/index.md` — architecture overview
3. `docs/architecture/hexagonal-architecture.md` — core architectural pattern
4. `docs/architecture/domain-boundaries.md` — bounded contexts
5. `docs/architecture/runtime-model.md` — execution model
6. `docs/architecture/specs/` — NLSpecs per component
7. `docs/engineering/user-guide/` — user-facing documentation

## Key documents

| File | What it covers |
|------|----------------|
| `docs/architecture/specs/safety-monitor.nlspec.md` | Safety Monitor behavioral contract |
| `docs/architecture/specs/failure-detection.nlspec.md` | Failure detection and confirmation |
| `docs/architecture/specs/mission-state-machine.nlspec.md` | Mission state machine (12 states) |
| `docs/architecture/specs/recovery-strategy.nlspec.md` | Recovery strategy selection |
| `docs/engineering/user-guide/scenarios.md` | Demo scenarios |
| `docs/engineering/user-guide/simulation.md` | Simulation guide |

## First-day checklist

- [ ] Read `docs/vision/index.md`
- [ ] Browse `docs/architecture/c4/` for system overview
- [ ] Read the 4 NLSpecs in `docs/architecture/specs/`
- [ ] Review `docs/engineering/standards.md`
- [ ] Run `mkdocs build --strict` to verify the doc site builds
- [ ] Browse `docs/engineering/user-guide/` for demo scenarios

## Validation paths

| Action | Command |
|--------|---------|
| Build docs site | `mkdocs build --strict` |
| Run doc server (dev) | `mkdocs serve` |
| Lint markdown | `npx markdownlint docs/` (if configured) |

## Questions?

Open an issue or ask the maintainer (Rémi Boivin).
