
# 4-Way Traffic Light Controller using SystemVerilog

## Overview
A Finite State Machine (FSM) based 4-Way Traffic Light Controller designed using SystemVerilog. The project manages traffic signals at a four-way intersection by controlling the sequence of RED, YELLOW, and GREEN lights for each direction.

## Features
- Four-direction traffic signal control (North, South, East, West).
- FSM-based architecture.
- Sequential state transitions.
- Clock-driven timing control.
- Synchronous operation and reset functionality.
- Safe traffic signal sequencing.

## Design Specifications
| Parameter | Description |
|---|---|
| HDL | SystemVerilog |
| Design | RTL Design |
| Architecture | Finite State Machine (FSM) |
| Simulation | HDL Simulator |
| Verification | SystemVerilog Testbench |

## Traffic Signal Operation
The controller manages traffic flow through four directions:
- North
- South
- East
- West

The FSM ensures that conflicting traffic directions do not receive GREEN signals simultaneously.

## Concepts Demonstrated
- Finite State Machine Design
- Sequential Logic
- State Transition Logic
- Clock-Based Timing Control
- RTL Design Methodology
- Functional Verification

## Repository Structure
```text
4-Way-Traffic-Light-Controller/
├── rtl/
│   └── traffic_light_controller.sv
├── testbench/
│   └── tb_traffic_light.sv
├── simulation/
│   └── waveform.png
├── docs/
│   └── fsm_diagram.png
└── README.md
```

## Simulation Results
Simulation waveforms are included to demonstrate state transitions and traffic signal sequencing for all four directions.

## Future Enhancements
- Pedestrian crossing functionality
- Emergency vehicle priority
- Adaptive traffic timing
- FPGA implementation

## Author
Electronics and Telecommunication Engineering

---
**Part of my RTL Design and VLSI Learning Portfolio.**
