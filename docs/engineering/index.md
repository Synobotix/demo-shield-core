---
ID: DOC-ENG-002
Revision: 1.0
Status: Approuvé
Author: Rémi Boivin
Approved by: Rémi Boivin (Architect)
Last modified: 2026-05-26
---

# Engineering Index

Entry point for engineering practices and contributor-facing operational standards.

## Contents

### [standards.md](standards.md)

Coding and repository conventions for the Shield Core project:

- **Stack** — C++17, CMake, GoogleTest
- **Architecture** — Hexagonal (ports and adapters), domain has zero external dependencies
- **Code style** — snake_case, RAII, constexpr, value semantics
- **Testing** — GoogleTest, `tests/` directory, coverage targets
- **Commits** — Conventional Commits (`type(scope): description`), one task = one commit
- **Documentation** — Markdown in `docs/`, NLSpecs in specs/, Mermaid + PlantUML for diagrams
- **Governance** — ADR required for structural changes
- **File conventions** — LF line endings, `snake_case`/`PascalCase`/`UPPER_CASE`/`kebab-case`

### [newcomer_guide.md](newcomer_guide.md)

Onboarding guide for new contributors:

- **What is Shield Core** — demonstration platform for reliable robotic engineering
- **Setup** — clone, no build required (architecture/design phase)
- **Project structure** — docs/vision/, docs/architecture/, docs/engineering/
- **Reading path** — vision/index.md → architecture/index.md → specs/
- **First-day checklist** — read vision, browse C4, read NLSpecs, build doc site
- **Validation** — `mkdocs build --strict`
- **Commit rules** — one per logical change, conventional format

### [user-guide/](user-guide/index.md)

User-facing documentation for Shield Core demo platform:

- **Installation** — prerequisites, directory structure, dependency setup
- **Quick Start** — run a demo mission end-to-end
- **CLI Reference** — commands, options, exit codes
- **Scenarios** — mission scenarios with failure injection
- **Simulation** — Gazebo-based simulation guide

---

| Maintainer/Author | Last modified |
|-------------------|---------------|
| Rémi Boivin       | 2026-05-22    |
