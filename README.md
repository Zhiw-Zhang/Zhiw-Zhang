# Hi, I'm Zhiwei Zhang 👋

**Embedded Systems · FPGA / RISC-V · Robotics · Hardware–Software Co-Design**

[![Blog](https://img.shields.io/badge/Blog-zhiw--zhang.github.io-0969da?style=flat)](https://zhiw-zhang.github.io/)
[![Repositories](https://img.shields.io/badge/GitHub-All%20Repositories-24292f?style=flat)](https://github.com/Zhiw-Zhang?tab=repositories)
![Focus](https://img.shields.io/badge/Focus-Embedded%20%7C%20FPGA%20%7C%20Robotics-2ea44f?style=flat)

我关注嵌入式系统、FPGA / RISC-V、硬件电路与机器人导航，偏好做**可运行、可测试、可验证**的软硬件协同项目。平时主要使用 C/C++ 和 Verilog，并结合 Python、Kotlin 及仿真工具推进完整系统落地。

I build runnable, testable, and verifiable systems across embedded firmware, FPGA / RISC-V, PCB hardware, and robotics navigation—primarily using C/C++ and Verilog alongside Python, Kotlin, and simulation tooling.

---

## Featured Projects / 精选项目

> **Status Legend / 状态说明**：`✅ Verified` 已完成并经实板/实车验证 · `🚧 In Progress` 核心软硬件/仿真已完成，待最终实物验收 · `🧪 Sim & Testbed` 仿真与测试台完成，作为参考工程保留 · `📦 Archived` 早期练手项目，已归档

### Hardware & Embedded / 硬件设计与嵌入式系统

- **[Bluetooth Scale / 蓝牙电子秤](https://github.com/Zhiw-Zhang/Bluetooth-Scale)** · `4-Layer PCB` `ngspice` `ESP32` `C++` `Kotlin` `BLE`
  - 全栈蓝牙电子秤：4 层 PCB（INA333 + ADS1232 模拟前端与锂电 Power-Path）、ngspice 稳定性仿真、ESP32 固件、BLE 二进制协议及原生 Kotlin Android 客户端。
  - *Full-stack BLE scale covering a 4-layer PCB (INA333 + ADS1232 analog front-end & Li-ion power path), ngspice stability simulation, ESP32 firmware, binary BLE protocol, and native Kotlin Android app.*
  - **状态 / Status**：`🚧 In Progress` — V2.1 PCB（严格 DRC 0 错误）、ngspice 仿真、固件（118 项 `static_assert`）、Android 客户端（13 项单测）与 10 Hz 双端模拟联调均已通过；待 V2.1 SMT 回板与标准砝码实测验收。 / *PCB V2.1 (0 DRC errors), simulation, firmware, app unit tests, and 10 Hz simulated BLE integration passed; pending V2.1 SMT bring-up & physical calibration.*

- **[MSPM0 Signal Analyzer / 信号分析仪](https://github.com/Zhiw-Zhang/MSPM0-Signal-Analyzer)** · `C` `TI MSPM0G3519` `ADC` `OLED`
  - 基于 TI MSPM0G3519 的波形识别（正弦 / 三角 / 方波）与参数测量系统（频率、Vpp、Vrms、Vdc、占空比）。
  - *Waveform classification (sine / triangle / square) and parameter measurement system on TI MSPM0G3519 with OLED readout.*
  - **状态 / Status**：`✅ Verified` — 基本与发挥项功能均已完成实板验证（正弦 10 Hz–4 kHz、波形分类 10 Hz–1 kHz，频率误差 < 1%，Vpp 误差 < 5%）。 / *Hardware-verified on MSPM0G3519 across basic and extended specs.*

- **[Gluttonous Snake / MSPM0 贪吃蛇](https://github.com/Zhiw-Zhang/Gluttonous-Snake)** · `C` `TI MSPM0G3519` `SPI OLED` `UART`
  - MSPM0G3519 上的 OLED 贪吃蛇，支持 4×4 矩阵键盘与 UART（VOFA+）双控交互及模块化 DriverLib 固件结构。
  - *OLED Snake game on TI MSPM0G3519 featuring 4×4 keypad + UART (VOFA+) dual control and modular DriverLib C firmware.*
  - **状态 / Status**：`✅ Verified` — 完整游戏逻辑、双控交互与模块化重构已完成并上板运行。 / *Completed and verified on hardware.*

- **[Digital Clock / 数字时钟](https://github.com/Zhiw-Zhang/Digital-Clock)** · `C` `TI MSPM0L1306` `OLED`
  - 电赛培训早期项目，实现 12/24h 时钟、万年历、3 路闹钟与计时器。
  - *Early NUEDC training project on TI MSPM0L1306 with 12/24h clock, calendar, 3 alarms, and timer.*
  - **状态 / Status**：`📦 Archived` — 核心功能已完成上板运行；早期单文件实现，闹钟/计时界面偶有显示瑕疵，已停止维护。 / *Working early single-file practice project with minor alarm/timer display quirks; no longer maintained.*

### FPGA / RISC-V & Robotics / 逻辑设计与机器人导航

- **[ACG720 RISC-V Soft-Core Navigation](https://github.com/Zhiw-Zhang/acg720-softcore-nav)** · `Verilog` `C` `Gowin FPGA` `RV32I` `APB`
  - GW5AT-60 FPGA 内嵌 RV32 软核（128 KB 片内 RAM、无 OS、全定点），经 APB 寄存器窗口实现路点导航与反应式避障。
  - *Bare-metal fixed-point waypoint navigation and reactive obstacle avoidance on a GW5AT-60 RV32 soft-core via an APB register bridge.*
  - **状态 / Status**：`✅ Verified` — 实车验证通过（1 m / 2 m 直线误差 ≤ 15 mm，90° 转角 89.45° / 89.97°，路点闭环 53 mm）；受 128 KB RAM 与单 ToF 限制，采用局部路点 + 反应式避障，不含全局建图。 / *Verified on physical robot; scoped to local waypoint + reactive avoidance due to 128 KB RAM & single-ToF constraints.*

- **[ROS 2 Indoor Navigation Sim / ACG720 Testbed](https://github.com/Zhiw-Zhang/ros2-indoor-nav-sim)** · `Python` `ROS 2 Jazzy` `Gazebo Sim` `Nav2`
  - 基于 ROS 2 Jazzy、Gazebo Sim、SLAM Toolbox 与 Nav2 的室内导航仿真及 ACG720 协议 / 虚拟底盘测试台。
  - *ROS 2 Jazzy + Gazebo Sim (SLAM Toolbox / Nav2) indoor navigation simulation and ACG720 protocol / virtual-chassis HIL testbed.*
  - **状态 / Status**：`🧪 Sim & Testbed` — 仿真链路、协议模型与 344 项纯逻辑测试已完成；现作参考与测试台保留，脱机软核实现已落地至 `acg720-softcore-nav`。 / *Simulation and 344 logic tests completed; retained as reference & HIL testbed while standalone execution lives in `acg720-softcore-nav`.*

### Desktop & Applied Software / 桌面与应用软件

- **[Calculator / 口算作业批改系统](https://github.com/Zhiw-Zhang/Calculator)** · `C++20` `SFML 3` `OpenCV` `Python` `Qwen-VL`
  - 基于 SFML 3、OpenCV 与 Qwen-VL 视觉模型的 Windows 桌面口算作业批改应用，支持拍照/导图批改、错题本、历史趋势图与练习模式（合作项目）。
  - *Collaborative Windows desktop app for arithmetic worksheet grading with SFML 3, OpenCV, and Qwen-VL, including mistake notebook, accuracy trends, and practice mode.*
  - **状态 / Status**：`✅ Verified` — 核心功能已完成可用（本地运行需按 README 配置 SFML / OpenCV 运行时 DLL 与 DashScope API Key）。 / *Feature-complete desktop app (requires local SFML/OpenCV DLLs and DashScope API key).*

---

## Tech Stack & Platforms / 技术栈与硬件平台

| Domain / 方向 | Stack & Tools / 技术与工具 |
| --- | --- |
| **Languages / 编程语言** | `C` · `C++ (C++20)` · `Verilog` · `Python` · `Kotlin` |
| **MCU & Embedded / 嵌入式平台** | `TI MSPM0 (G3519 / L1306)` · `ESP32 (BLE GATT)` · `DriverLib / SysConfig` · `UART / SPI / I²C / ADC` |
| **FPGA & Soft-Core / 逻辑与软核** | `Gowin GW5AT-60 (ACG720)` · `GoRV32 Nano (RV32I)` · `APB Bus` · `Gowin EDA & GMD` |
| **Hardware & Sim / 硬件与仿真** | `EasyEDA Pro (4-Layer PCB / SMT)` · `ngspice` · `Analog Front-End (INA333 / ADS1232)` |
| **Robotics & Vision / 机器人与视觉** | `ROS 2 Jazzy` · `Gazebo Sim` · `SLAM Toolbox & Nav2` · `OpenCV` · `SFML 3` |
| **Workflow / 工具与文档** | `Git` · `Make / Gradle / PowerShell` · `Jekyll` |

---

## More / 更多

- [Personal Blog / 个人博客](https://zhiw-zhang.github.io/) — 项目实践、技术笔记与排错记录
- [All Repositories / 所有公开仓库](https://github.com/Zhiw-Zhang?tab=repositories)
