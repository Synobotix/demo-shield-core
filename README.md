<a id="readme-top"></a>
[![MIT License][license-shield]][license-url]
[![C++17][cpp-shield]][cpp-url]
[![CMake][cmake-shield]][cmake-url]

<br />
<div align="center">
<h3 align="center">demo-shield-core</h3>

  <p align="center">
    Drone safety heartbeat system — hexagonal architecture with Shadow Kalman divergence detection, safety monitoring, state machine, and recovery engine.
    <br />
    <a href="docs/index.md"><strong>Explore the docs »</strong></a>
  </p>
</div>

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#project-structure">Project Structure</a></li>
    <li><a href="#architecture">Architecture</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</details>

## About The Project

**demo-shield-core** is a demonstration resilient drone system written in C++17. It runs a safety heartbeat loop that:

1. Reads sensor data (altitude, velocity, battery, GPS)
2. Runs a **Shadow Kalman filter** to detect sensor divergence between the expected (simulated) and real observation streams
3. Evaluates **safety rules** (altitude floor/ceiling, descent rate, velocity limits, battery level)
4. Triggers **recovery actions** (land immediately, return-to-launch, safe hover)
5. Transitions a **mission state machine** (8 states, 12 events)

The architecture follows a **hexagonal (ports-and-adapters)** pattern with `ISensorPort`, `IControlPort`, and `ITelemetryPort` interfaces isolating domain logic from platform concerns.

**Current status:** Core domain logic (safety rules, state machine, recovery engine) is implemented and tested. The `ShadowKalman` class has a defined contract and tests but the implementation bodies are stubs.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



### Built With

* [![C++17][cpp-shield]][cpp-url]
* [![CMake][cmake-shield]][cmake-url]
* [![GoogleTest][gtest-shield]][gtest-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>


## Getting Started

### Prerequisites

* C++17 compatible compiler (GCC 8+, Clang 10+, MSVC 2019+)
* CMake 3.16+
* Git

### Installation

1. Clone the repo
   ```sh
   git clone https://github.com/Synobotix/demo-shield-core.git
   cd demo-shield-core
   ```
2. Configure and build
   ```sh
   cmake -B build
   cmake --build build
   ```
3. Run the demo
   ```sh
   ./build/src/demo_shield_core
   ```
4. Run tests
   ```sh
   ctest --test-dir build
   ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>


## Usage

The demo runs a 200-tick safety heartbeat loop at ~50 Hz. At tick 100, a "stuck" sensor failure is injected. The Shadow Kalman filter detects divergence, safety rules are evaluated, and the recovery engine triggers the appropriate action.

```
=== demo-shield-core: Safety Heartbeat ===
[TICK 100] Sensor stuck failure injected
[SHADOW] Divergence detected! confidence=0.32
[TICK 101] Descent rate exceeds 2 m/s below 5m altitude → action: 1 (LandImmediately)
[RECOVERY] Land initiated
=== Demo complete ===
```

See the [specification](specs/shadow-metric-nlspec.md) for detailed behavioral contracts.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Project Structure

```
demo-shield-core/
├── CMakeLists.txt              # Root build config
├── src/
│   ├── CMakeLists.txt
│   ├── main.cpp                # Entry point — safety heartbeat loop
│   ├── domain/                 # Pure domain logic (no platform deps)
│   │   ├── CMakeLists.txt      → libdemo_domain.a
│   │   ├── ports/              # Port interfaces (ISensorPort, IControlPort, ITelemetryPort)
│   │   ├── safety/             # Safety rule evaluation
│   │   ├── mission/            # State machine (8 states, 12 events)
│   │   ├── metrics/            # Shadow Kalman divergence detector
│   │   └── recovery/           # Recovery action planner
│   ├── platform/               # Platform adapters (simulation)
│   │   ├── CMakeLists.txt      → libdemo_platform.a
│   │   └── simulation/         # SimSensor, SimControl
│   └── tests/                  # GoogleTest unit tests
│       └── domain/
│           ├── test_safety_rules.cpp
│           ├── test_state_machine.cpp
│           └── test_shadow_kalman.cpp
├── specs/                      # Behavioral specifications
│   └── shadow-metric-nlspec.md
└── docs/                       # MkDocs project documentation
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Architecture

```mermaid
graph TB
    subgraph Domain["Domaine (entités)"]
        CORE["Cœur métier : mission, safety, diagnostics<br/>Aucune dépendance technique"]
    end
    PORTS["Ports (interfaces abstraites)"]
    subgraph Adapters["Adaptateurs"]
        A1[Adaptateur ROS 2]
        A2[Adaptateur PX4]
        A3[Adaptateur Simulation]
    end

    Domain --> PORTS
    PORTS --> A1
    PORTS --> A2
    PORTS --> A3
```

For full C4 model, data flow, and architecture documentation, see [docs/architecture/](docs/architecture/index.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## License

Distributed under the MIT License. See `LICENSE` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contact

Rémi Boivin

Project Link: [https://github.com/Synobotix/demo-shield-core](https://github.com/Synobotix/demo-shield-core)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

[license-shield]: https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge
[license-url]: LICENSE
[cpp-shield]: https://img.shields.io/badge/C++-17-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white
[cpp-url]: https://isocpp.org/
[cmake-shield]: https://img.shields.io/badge/CMake-3.16+-064F8C?style=for-the-badge&logo=cmake&logoColor=white
[cmake-url]: https://cmake.org/
[gtest-shield]: https://img.shields.io/badge/Test-GoogleTest-4285F4?style=for-the-badge&logo=google&logoColor=white
[gtest-url]: https://github.com/google/googletest
