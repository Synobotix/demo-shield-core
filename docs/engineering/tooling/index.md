# Tooling Summary

## Language & Runtime

- **C++17** (C++20 features allowed per-module)
- **CMake** 3.25+ — build system
- **Python** 3.11 — simulation scripts, code generation

## Build & Test

- **CMake** + **Ninja** for builds
- **GoogleTest** for unit and integration tests
- **clang-tidy** / **clang-format** for linting and formatting
- **gcovr** / **lcov** for coverage

## Documentation

- **MkDocs** with Material theme for the documentation site
- **Mermaid** and **PlantUML** for diagrams
- **markdownlint** for Markdown quality

## Simulation

- **Gazebo Harmonic** — simulation environment
- **PX4 SITL** — firmware simulation
- **MAVSDK** — PX4 communication library

## Governance

- **OpenCode** for AI-agent assisted development workflow
- **Conventional Commits** for commit message format

## Pages

### [build.md](build.md)

Build tooling configuration — compilers, formatters, linters.

### [testing/unitest.md](testing/unitest.md)

Unit-level validation: deterministic business logic, input validation, branching behavior, error handling.

### [testing/e2e_tests.md](testing/e2e_tests.md)

End-to-end validation: mission scenarios, failure/recovery cycles.

### [documentation-rules.md](documentation-rules.md)

Rules for maintaining the project documentation — MkDocs structure, diagram conventions, review process.

### [ci.md](ci.md)

CI pipeline configuration — build, test, lint, coverage.

### [ci-policy.md](ci-policy.md)

CI integration rules — branch policy, merge gates, pre-commit hooks.

### [monitoring.md](monitoring.md)

Runtime monitoring — metrics, alerts, dashboards.
