# Hi, I'm Zhiw-Zhang 👋

**Embedded Systems · FPGA / RISC-V · Robotics · Hardware–Software Co-Design**

[![Blog](https://img.shields.io/badge/Blog-zhiw--zhang.github.io-0969da?style=flat)](https://zhiw-zhang.github.io/)
[![Repositories](https://img.shields.io/badge/GitHub-All%20Repositories-24292f?style=flat)](https://github.com/Zhiw-Zhang?tab=repositories)
![Focus](https://img.shields.io/badge/Focus-Embedded%20%7C%20FPGA%20%7C%20Robotics-2ea44f?style=flat)

[中文](README.md) · English

I focus on embedded systems, FPGA / RISC-V, circuit design, and robotics navigation, aiming to build **runnable, testable, and verifiable** hardware–software systems. I work primarily with C/C++ and Verilog alongside Python, Kotlin, and simulation tooling from board-level hardware up to applications.

---

## Featured Projects

> `✅ Verified` Completed and verified on hardware or end-to-end · `🚧 In Progress` Core design and simulated integration done, pending final hardware bench test · `🧪 Sim & Testbed` Simulation and testbed completed, kept as reference · `📦 Archived` Early practice project, no longer maintained

### Hardware & Embedded

- **[Bluetooth-Scale](https://github.com/Zhiw-Zhang/Bluetooth-Scale)** · `JLCPCB EDA Pro` `ngspice` `ESP32` `C++` `Kotlin` `BLE`
  - Full-stack Bluetooth digital scale spanning PCB hardware design (INA333 + ADS1232 analog front-end & Li-ion power path), ngspice stability simulation, ESP32 firmware, binary BLE protocol, and a native Kotlin Android app.
  - **Status**: `🚧 In Progress` — V2.1 PCB layout (0 strict DRC errors), ngspice simulation, ESP32 firmware (118 compile-time `static_assert` checks), Android app (13 unit tests), and 10 Hz simulated BLE integration passed; pending V2.1 board bring-up and physical calibration.

- **[MSPM0-Signal-Analyzer](https://github.com/Zhiw-Zhang/MSPM0-Signal-Analyzer)** · `C` `TI MSPM0` `ADC` `OLED`
  - Waveform classification (sine / triangle / square) and parameter measurement system on TI MSPM0G3519 measuring frequency, Vpp, Vrms, DC offset, and duty cycle.
  - **Status**: `✅ Verified` — Verified on hardware across basic and extended requirements (10 Hz–4 kHz sine, 10 Hz–1 kHz classification, < 1% frequency error, < 5% Vpp error).

- **[Gluttonous-Snake](https://github.com/Zhiw-Zhang/Gluttonous-Snake)** · `C` `TI MSPM0` `SPI OLED` `UART`
  - OLED Snake game on TI MSPM0G3519 featuring 4×4 matrix keypad + UART (VOFA+) dual control, pause/resume, and modular DriverLib C firmware.
  - **Status**: `✅ Verified` — Complete game logic, dual control interface, and modular firmware verified on hardware.

- **[Digital-Clock](https://github.com/Zhiw-Zhang/Digital-Clock)** · `C` `TI MSPM0` `OLED`
  - Early NUEDC training project on TI MSPM0L1306 implementing a 12/24-hour clock, calendar, 3 independent alarms, and a timer.
  - **Status**: `📦 Archived` — Core features run on hardware; early single-file implementation with occasional display quirks in alarm/timer screens, no longer maintained.

### FPGA & Robotics

- **[acg720-softcore-nav](https://github.com/Zhiw-Zhang/acg720-softcore-nav)** · `Verilog` `C` `Gowin GW5AT-60` `RISC-V`
  - Bare-metal fixed-point waypoint navigation and reactive obstacle avoidance running on a RISC-V soft-core inside a Gowin GW5AT-60 FPGA (128 KB on-chip RAM, no OS), driving the chassis and sensors through register windows.
  - **Status**: `✅ Verified` — Verified on the physical robot (≤ 15 mm error on 1 m / 2 m straight runs, 89.45° / 89.97° 90° turns, 53 mm loop closure); scoped to local waypoint + reactive avoidance without global mapping due to 128 KB RAM and single-ToF constraints.

- **[ros2-indoor-nav-sim](https://github.com/Zhiw-Zhang/ros2-indoor-nav-sim)** · `Python` `ROS 2 Jazzy` `Gazebo Sim` `SLAM Toolbox` `Nav2`
  - Indoor autonomous navigation simulation using ROS 2 Jazzy, Gazebo Sim, SLAM Toolbox, and Nav2, paired with an ACG720 chassis protocol and virtual-chassis testbed.
  - **Status**: `🧪 Sim & Testbed` — Simulation stack, protocol model, and 344 pure logic tests completed; kept as a reference and HIL testbed while standalone execution lives in `acg720-softcore-nav`.

### Desktop Software

- **[Calculator](https://github.com/Zhiw-Zhang/Calculator)** · `C++20` `SFML 3` `OpenCV` `Python` `Qwen-VL`
  - Collaborative Windows desktop app for arithmetic worksheet grading built with SFML 3, OpenCV, and Qwen-VL, supporting camera/image grading, AI answer generation, mistake notebook, accuracy trends, and practice mode.
  - **Status**: `✅ Verified` — Core desktop workflow and analytics complete (running locally requires SFML / OpenCV runtime DLLs and a DashScope API key per the repo README).

---

## Tech Stack & Platforms

| Domain | Stack & Tools |
| --- | --- |
| **Languages** | `C` · `C++ (C++20)` · `Verilog` · `Python` · `Kotlin` |
| **FPGA & Digital** | `Intel (Altera) Cyclone IV (EP4CE6)` · `Gowin GW5AT-60 (ACG720)` · `Quartus` · `Gowin EDA / GMD` · `ModelSim` |
| **MCU & Embedded** | `TI MSPM0 (G3519 / L1306)` · `ESP32 (BLE GATT)` · `Keil MDK / TI SysConfig / DriverLib` · `UART / SPI / I²C / ADC` |
| **Hardware & Circuit Sim** | `JLCPCB EDA Pro` · `Multisim` · `ngspice` |
| **Robotics & Vision** | `ROS 2 Jazzy` · `Gazebo Sim` · `SLAM Toolbox / Nav2` · `OpenCV` · `SFML 3` |
| **Workflow** | `Git` · `Make / Gradle` · `Jekyll` |

---

## Links

- [Personal Blog](https://zhiw-zhang.github.io/) — Project write-ups, learning notes, and debugging logs
- [All Public Repositories](https://github.com/Zhiw-Zhang?tab=repositories)
