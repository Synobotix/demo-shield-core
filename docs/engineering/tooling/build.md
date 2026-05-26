---
ID: DOC-ENG-004
Revision: 1.0
Status: Draft
Author: Rémi Boivin
Last modified: 2026-05-26
---

# Build Tooling

## C++

- **Build system:** CMake 3.25+
- **Generator:** Ninja (preferred) or Unix Makefiles
- **Compiler:** GCC 11+ or Clang 16+
- **Format:** clang-format (config: `.clang-format`)
- **Lint:** clang-tidy (config: `.clang-tidy`)
- **Static analysis:** cppcheck
- **Coverage:** gcovr / lcov

## Python (simulation & tooling)

- **Runtime:** Python 3.11
- **Package management:** uv or pip
- **Lint/format:** ruff

## Simulation

- **Simulator:** Gazebo Harmonic
- **Firmware:** PX4 SITL
- **Communication:** MAVSDK

## Build Commands

```bash
# Configure
cmake -B build -DCMAKE_BUILD_TYPE=Debug -G Ninja

# Build
cmake --build build --parallel

# Run tests
ctest --test-dir build --output-on-failure

# Coverage
cmake --build build --target coverage
```

## Notes

- Tool versions are managed per project configuration (see `CMakeLists.txt`).
- Use CI to enforce formatting and linting once source code exists.
