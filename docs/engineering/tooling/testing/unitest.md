# Unit Tests

Scope, conventions, and rules for unit-level validation. Shield Core uses GoogleTest as the test framework with CTest as the test runner.

## Stack

| Aspect | Choice |
|--------|--------|
| Framework | GoogleTest (gtest) |
| Runner | CTest |
| Location | `tests/` mirroring `src/` structure |
| Naming | `*_test.cpp` |
| Coverage | gcovr / lcov |

## What Unit Tests Cover

Test these in isolation, without network, filesystem, or external services:

- **Domain logic** — all business rules, state transitions, calculations
- **Input validation** — boundary values, malformed input, type enforcement
- **Branching behavior** — conditionals, error paths, edge cases
- **Port interface contracts** — argument types, return types, error signatures
- **Pure functions** — anything deterministic given the same inputs

Domain logic must have zero external dependencies — this makes unit testing straightforward. No mocking needed for pure domain code.

## What Unit Tests Avoid

| Pitfall | Why |
|---------|-----|
| Mocking external services | Use integration tests instead |
| Testing implementation details | Test behavior, not function internals |
| Testing generated code | Test the generator, not its output |
| Testing configuration wiring | Config loading is covered by integration tests |
| Snapshot-heavy tests | Fragile — prefer assertion-based tests |

## Conventions

### File placement

```
tests/
├── domain/
│   ├── mission_state_machine_test.cpp
│   ├── safety_condition_test.cpp
│   └── recovery_strategy_test.cpp
├── ports/
│   └── sensor_port_test.cpp
└── adapters/
    └── ros2_bridge_test.cpp
```

### Naming

- File: `module_test.cpp`
- Test suite: `TEST(ModuleName, ...)`
- Test name: describes expected behavior, not the code path

```cpp
// Good
TEST(SafetyCondition, RejectsAltitudeAboveMaximum) { ... }

// Bad
TEST(SafetyCondition, ReturnsFalseWhenAltitudeExceedsMax) { ... }
```

### Structure a test file

```cpp
#include <gtest/gtest.h>
#include "domain/safety_condition.hpp"

TEST(SafetyCondition, AcceptsAltitudeWithinBounds) {
    SafetyCondition cond(50.0);
    EXPECT_TRUE(cond.evaluate({.altitude = 30.0}));
}

TEST(SafetyCondition, RejectsAltitudeAboveMaximum) {
    SafetyCondition cond(50.0);
    EXPECT_FALSE(cond.evaluate({.altitude = 60.0}));
}
```

## Running Tests

```bash
# Build and run all tests
cmake --build build && ctest --test-dir build

# Run with verbose output
ctest --test-dir build -V

# Run specific test
./build/tests/safety_condition_test

# Run with coverage
cmake --build build --target coverage
```

## Coverage Targets

Coverage targets are defined per module (planned). General guideline:

| Layer | Target |
|-------|--------|
| Domain logic | 90%+ line coverage |
| Port interfaces | 80%+ line coverage |
| Adapters | 70%+ line coverage |

These are targets, not hard gates.

## Related

- `e2e_tests.md` — Integration and end-to-end testing
- `docs/engineering/standards.md` — Testing section
- `docs/engineering/tooling/build.md` — Build toolchain
