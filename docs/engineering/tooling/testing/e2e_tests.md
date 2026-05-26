# End-to-End Tests

Scope, conventions, and rules for end-to-end validation. Shield Core is a robotic platform — E2E testing means running full mission scenarios against the simulation environment and asserting on mission outcomes, state transitions, and recovery behavior.

## Stack

| Aspect | Choice |
|--------|--------|
| Framework | GoogleTest |
| Simulation | Gazebo Harmonic + PX4 SITL |
| Location | `tests/e2e/` |
| Naming | `*_e2e_test.cpp` |
| CI | GitHub Actions (separate job, planned) |

## What E2E Tests Cover

Test the full system as a black box. These validate that components work together correctly:

- **Mission scenarios** — full lifecycle: IDLE → ARMED → TAKEOFF → NAVIGATING → LANDING → COMPLETED
- **Failure detection** — inject sensor failure, verify DETECTED → DIAGNOSING → RECOVERING
- **Safety veto** — trigger a safety condition, verify command is blocked
- **Recovery strategies** — landing, sensor reset, SLAM recalibration
- **Scenario replay** — same scenario, same inputs, same transitions

## What E2E Tests Avoid

| Pitfall | Why |
|---------|-----|
| Testing domain logic | Covered by unit tests — E2E is too slow and brittle |
| Testing adapter internals | Covered by integration tests |
| Flaky assertions | Prefer state-based checks over exact timing |
| Network-dependent tests | Simulation runs locally, no external services |

## Conventions

### File placement

```
tests/
└── e2e/
    ├── mission_e2e_test.cpp       # Full mission lifecycle
    ├── failure_recovery_e2e.cpp   # Failure → diagnose → recover
    └── safety_veto_e2e.cpp        # Safety condition enforcement
```

### Naming

- File: `*_e2e_test.cpp`
- Test descriptions describe the scenario, not the code.

### Writing an E2E test

```cpp
#include <gtest/gtest.h>

TEST(MissionE2E, RunsFullMissionLifecycle) {
    // Arrange: load scenario, configure simulation
    // Act: execute mission
    // Assert: verify state transitions and final state
}
```

## Running E2E Tests

```bash
# Build and run all E2E tests
cmake --build build && ctest --test-dir build -R e2e

# Run a specific E2E test suite
./build/tests/e2e/mission_e2e_test
```

E2E tests require Gazebo Harmonic and PX4 SITL installed. They are not run on every commit — they execute in a separate CI job on push to main or release branches.

## Test Environment

E2E tests require:

- Gazebo Harmonic installed
- PX4 SITL firmware built
- Clean simulation state (no leftover processes)

## CI Configuration (Planned)

```yaml
e2e:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    - uses: ros-tooling/setup-ros@v0.7
    - run: sudo apt install gazebo-harmonic
    - run: cmake -B build && cmake --build build
    - run: ctest --test-dir build -R e2e
```

## When to Add an E2E Test

Add one when:

- A new mission scenario is defined
- A new failure mode is documented
- A recovery strategy changes
- A critical failure mode was fixed (regression guard)

Do NOT add E2E tests for:

- Logic that can be validated at unit or integration level
- Temporary features or experiments
- Configuration edge cases

## Related

- `unitest.md` — Unit-level testing
- `docs/engineering/standards.md` — Testing section
- `docs/engineering/tooling/build.md` — Build toolchain
- `docs/engineering/tooling/ci.md` — CI pipeline configuration
