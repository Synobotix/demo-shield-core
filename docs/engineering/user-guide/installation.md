# Installation

## Prerequisites

- Compilateur C++17 : GCC 8+, Clang 10+, MSVC 2019+
- CMake 3.16+
- Git

## Clone and Build

```sh
git clone https://github.com/Synobotix/demo-shield-core.git
cd demo-shield-core
cmake -B build
cmake --build build
```

The built binary is located at `build/src/demo_shield_core`.

## File Structure After Build

```
demo-shield-core/
├── build/
│   └── src/
│       └── demo_shield_core       # Binaire principal
├── config/                         # Fichiers de configuration YAML
│   ├── default.yaml                # Configuration par défaut
│   └── scenarios/                  # Scénarios de démonstration
│       ├── basic.yaml              # Scénario de base
│       └── advanced.yaml           # Scénario avancé
├── docs/                           # Documentation
└── specs/                          # Spécifications NLSpec
```

## Running Tests

```sh
ctest --test-dir build
```

Unit tests cover:
- Safety rules (altitude, velocity, battery)
- State machine (12 states, all transitions)
- Shadow Kalman filter (divergence detection)
