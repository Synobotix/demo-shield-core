---
ID: DOC-ENG-001
Revision: 1.0
Status: Approuvé
Author: Rémi Boivin
Approved by: Rémi Boivin (Architect)
Last modified: 2026-05-26
---

# Engineering Standards

This document captures durable engineering conventions for the Shield Core project.

## Language & Runtime

- **Language:** C++17 (C++20 features allowed per-module with justification)
- **Build system:** CMake 3.25+
- **Test framework:** GoogleTest
- **Lint:** clang-tidy (config: `.clang-tidy`)
- **Format:** clang-format (config: `.clang-format`)
- **Static analysis:** clang-tidy, cppcheck
- **Coverage:** gcovr / lcov

## Architecture

- **Pattern:** Hexagonal (ports and adapters). Domain logic must have **zero external dependencies** beyond C++ standard library.
- **Layer isolation:** Domain never imports from adapters. Adapters implement port interfaces (abstract base classes).
- **Inbound ports** define what the domain exposes (commands, config, events).
- **Outbound ports** define what the domain consumes (sensor data, control, telemetry).
- **New external dependencies** must be justified via ADR. Prefer standard library or well-established libraries (Eigen, fmt).

## Code style

- **Naming:** `snake_case` for functions and variables, `PascalCase` for classes, `UPPER_CASE` for constants and enums, `kebab-case` for filenames.
- Prefer explicitness over implicit behavior. No `auto` where the type is not obvious.
- No unrelated refactoring during feature work (minimal change rule).
- Use `constexpr` where possible. Prefer value semantics over raw pointers.
- RAII for resource management. No naked `new`/`delete`.
- Descriptive variable names. Avoid single-letter names except in trivial lambdas or loop indices.
- Header files: `.hpp` — implementation files: `.cpp`.
- Include guard style: `#pragma once`.

## Testing

- **Framework:** GoogleTest (gtest)
- **Test location:** `tests/` directory, mirroring `src/` structure
- **Naming:** `*_test.cpp`
- **Coverage target:** defined per module (planned)
- **Domain logic tests:** no mocking needed — domain is pure C++
- **Adapter tests:** use test doubles implementing port interfaces
- **Simulation tests:** replay scenarios via Simulation Bridge

### Test commands

```bash
# Build and run all tests
cmake --build build && ctest --test-dir build

# Run with verbose output
ctest --test-dir build -V

# Run specific test suite
./build/tests/safety_monitor_test
```

## Commits

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
type(scope): description
```

Types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `style`.

- One logical change per commit.
- Must explain why the modification/implementation.

## Documentation

- **Code:** No comments in production code unless the "why" is not obvious from the "what".
- **Architecture:** Markdown in `docs/architecture/` with Mermaid and PlantUML diagrams.
- **Specifications:** NLSpecs in `docs/architecture/specs/` — normative, versioned.
- **Documentation site:** Built with MkDocs (Material theme).
- **C4 model:** Architecture diagrams via PlantUML, 4 levels (Context → Container → Component → Code).

## Governance

- Any structural change requires an ADR (`docs/architecture/adr/`).
- Architectural invariants must not change without an ADR.
- Document control follows ISO 10013 guidelines: each document has a unique ID, revision, status, and approver.

## File conventions

- No trailing whitespace.
- Unix line endings (LF).
- One statement per line.
- 2-space YAML indentation.
- `kebab-case` for documentation filenames.

---

## Change History

| Rev | Date | Author | Description |
|-----|------|--------|-------------|
| 1.0 | 2026-05-26 | Rémi Boivin | Réécriture complète pour Shield Core (C++/CMake/GoogleTest) |

---

| Author      | Last modified |
|-------------|---------------|
| Rémi Boivin | 2026-05-26    |
