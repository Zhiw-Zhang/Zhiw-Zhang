# Hi, I'm Zhiw-Zhang 👋

**Embedded Systems · FPGA / RISC-V · Robotics · Hardware–Software Co-Design**

[![Blog](https://img.shields.io/badge/Blog-zhiw--zhang.github.io-0969da?style=flat)](https://zhiw-zhang.github.io/)
[![Repositories](https://img.shields.io/badge/GitHub-All%20Repositories-24292f?style=flat)](https://github.com/Zhiw-Zhang?tab=repositories)
![Focus](https://img.shields.io/badge/Focus-Embedded%20%7C%20FPGA%20%7C%20Robotics-2ea44f?style=flat)

中文 · [English](README.en.md)

我关注嵌入式系统、FPGA / RISC-V、硬件电路与机器人导航，偏好做**可运行、可测试、可验证**的软硬件协同项目。日常主要使用 C/C++ 与 Verilog，并结合 Python、Kotlin 及电路/机器人仿真工具完成从底层硬件到上层应用的系统落地。

---

## Featured Projects

> `✅ Verified` 已完成并经实板/实车或完整功能验证 · `🚧 In Progress` 核心设计与仿真联调已完成，待最终实物验收 · `🧪 Sim & Testbed` 仿真与测试台已完成，作为参考工程保留 · `📦 Archived` 早期练手项目，已停止维护

### Hardware & Embedded

- **[Bluetooth-Scale](https://github.com/Zhiw-Zhang/Bluetooth-Scale)** · `嘉立创 EDA 专业版` `ngspice` `ESP32` `C++` `Kotlin` `BLE`
  - 全栈蓝牙电子秤项目，覆盖 PCB 硬件设计（INA333 + ADS1232 模拟前端与锂电路径管理）、ngspice 稳定性仿真、ESP32 固件、BLE 二进制协议及原生 Kotlin Android 客户端。
  - **状态**：`🚧 In Progress` — V2.1 硬件版图（严格 DRC 0 错误）、ngspice 仿真、ESP32 固件（118 项编译期 `static_assert`）、Android 客户端（13 项单元测试）及双端 10 Hz 模拟联调均已通过；待 V2.1 实板回板与标准砝码实测验收。

- **[MSPM0-Signal-Analyzer](https://github.com/Zhiw-Zhang/MSPM0-Signal-Analyzer)** · `C` `TI MSPM0` `ADC` `OLED`
  - 基于 TI MSPM0G3519 的波形识别（正弦波 / 三角波 / 方波）与参数测量系统，支持频率、峰峰值、有效值、直流偏置与占空比测量。
  - **状态**：`✅ Verified` — 基本要求与发挥项均已通过实板验证（正弦波 10 Hz–4 kHz、波形分类 10 Hz–1 kHz，频率误差 < 1%，Vpp 误差 < 5%）。

- **[Gluttonous-Snake](https://github.com/Zhiw-Zhang/Gluttonous-Snake)** · `C` `TI MSPM0` `SPI OLED` `UART`
  - 基于 TI MSPM0G3519 的 OLED 贪吃蛇，支持 4×4 矩阵键盘与 UART（VOFA+）双控交互、暂停/继续与模块化 DriverLib 固件结构。
  - **状态**：`✅ Verified` — 完整游戏逻辑、双控交互与模块化重构已完成并实板运行。

- **[Digital-Clock](https://github.com/Zhiw-Zhang/Digital-Clock)** · `C` `TI MSPM0` `OLED`
  - 电子设计竞赛培训早期项目，基于 TI MSPM0L1306 实现 12/24 小时制时钟、万年历、3 路闹钟与计时器。
  - **状态**：`📦 Archived` — 核心功能已完成并可上板运行；属早期单文件练手实现，闹钟/计时界面偶有显示瑕疵，现已停止维护。

### FPGA & Robotics

- **[acg720-softcore-nav](https://github.com/Zhiw-Zhang/acg720-softcore-nav)** · `Verilog` `C` `高云 GW5AT-60` `RISC-V`
  - 在高云 GW5AT-60 FPGA 中内嵌 RISC-V 软核（128 KB 片内 RAM、无操作系统、全定点运算），经寄存器窗口控制底盘与传感器，实现路点导航与反应式避障。
  - **状态**：`✅ Verified` — 实车验证通过（1 m / 2 m 直线定位误差 ≤ 15 mm，90° 转角 89.45° / 89.97°，路点闭环误差 53 mm）；受 128 KB 片内 RAM 与单 ToF 传感器限制，仅实现局部路点与反应式避障，不含全局建图。

- **[ros2-indoor-nav-sim](https://github.com/Zhiw-Zhang/ros2-indoor-nav-sim)** · `Python` `ROS 2 Jazzy` `Gazebo Sim` `SLAM Toolbox` `Nav2`
  - 基于 ROS 2 Jazzy、Gazebo Sim、SLAM Toolbox 与 Nav2 的室内自主导航仿真环境，同时包含 ACG720 底盘协议与虚拟底盘测试台。
  - **状态**：`🧪 Sim & Testbed` — 仿真链路、协议模型及 344 项纯逻辑测试均已完成；当前作为参考工程与 HIL 测试台保留，最终脱机导航实现已独立至 `acg720-softcore-nav`。

### Desktop Software

- **[Calculator](https://github.com/Zhiw-Zhang/Calculator)** · `C++20` `SFML 3` `OpenCV` `Python` `Qwen-VL`
  - 基于 SFML 3、OpenCV 与 Qwen-VL 视觉模型的 Windows 桌面口算作业批改应用，支持拍照/导图批改、AI 答案生成、错题本、历史正确率趋势图与口算练习（合作项目）。
  - **状态**：`✅ Verified` — 核心桌面流程与统计功能已完成可用（本地运行需按仓库说明自行准备 SFML / OpenCV 运行时 DLL 与 DashScope API Key）。

---

## Tech Stack & Platforms

| Domain | Stack & Tools |
| --- | --- |
| **Languages** | `C` · `C++ (C++20)` · `Verilog` · `Python` · `Kotlin` |
| **FPGA & Digital** | `Intel (Altera) Cyclone IV (EP4CE6)` · `高云 GW5AT-60 (ACG720)` · `Quartus` · `高云云源（Gowin EDA）/ GMD` · `ModelSim` |
| **MCU & Embedded** | `TI MSPM0 (G3519 / L1306)` · `ESP32 (BLE GATT)` · `Keil MDK / TI SysConfig / DriverLib` · `UART / SPI / I²C / ADC` |
| **Hardware & Circuit Sim** | `嘉立创 EDA 专业版` · `Multisim` · `ngspice` |
| **Robotics & Vision** | `ROS 2 Jazzy` · `Gazebo Sim` · `SLAM Toolbox / Nav2` · `OpenCV` · `SFML 3` |
| **Workflow** | `Git` · `Make / Gradle` · `Jekyll` |

---

## Links

- [Personal Blog](https://zhiw-zhang.github.io/) — 项目实践、技术笔记与排错记录
- [All Public Repositories](https://github.com/Zhiw-Zhang?tab=repositories)
