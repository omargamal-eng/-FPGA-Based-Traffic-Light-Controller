# 🚦 FPGA Traffic Light Controller with 7-Segment Display

This project implements a **traffic light controller system** on an FPGA using Verilog HDL.  
The controller uses a **Finite State Machine (FSM)** to manage traffic lights for **North** and **East** directions, with countdown timers displayed on a **dual 7-segment display**.

---

## 📌 Features
- Two-way traffic light control (North & East).
- FSM with 4 states:
  - **s0**: North Green, East Red  
  - **s1**: North Yellow, East Red  
  - **s2**: East Green, North Red  
  - **s3**: East Yellow, North Red  
- Sensor inputs (`sN`, `sE`) for demand-based transitions.
- 1 Hz clock divider for FSM timing.
- 100 Hz clock divider for display multiplexing.
- Dual-digit countdown timer on 7-segment.

---

## 📂 Project Files
- `tc.v` → Main RTL design (FSM, counters, 7-seg logic)  
- `tb_tc.v` → Testbench for simulation  
- `basys3.xdc` → Constraints file (Basys 3 FPGA pin mapping)  
- `README.md` → Project documentation  

---

## 🛠 Requirements
- [Xilinx Vivado](https://www.xilinx.com/support/download.html) (tested with Vivado 2022.2+)
- Basys 3 (XC7A35T-1CPG236C) FPGA board
- ModelSim / Vivado Simulator for testbench simulation

---

## 🚀 Usage

1. Open Vivado → Create New Project.  
2. Add sources (`tc.v`), simulation sources (`tb_tc.v`), and constraints (`basys3.xdc`).  
3. Select FPGA part: `xc7a35tcpg236-1`.  
4. Run **Behavioral Simulation** to verify design.  
5. Run **Synthesis → Implementation → Generate Bitstream**.  
6. Program the Basys 3 FPGA board with the generated `.bit` file.

---

## 🎛 I/O Mapping

### Inputs
- `CLOCK_50` → 50 MHz onboard clock  
- `reset_n` → Reset (switch, active low)  
- `sN` → North sensor (switch)  
- `sE` → East sensor (switch)  

### Outputs
- `GN, YN, RN` → North traffic lights (Green, Yellow, Red)  
- `GE, YE, RE` → East traffic lights (Green, Yellow, Red)  
- `HEX[6:0]` → 7-segment segments (a–g)  
- `EN1, EN2` → 7-segment digit enables  

---

## 👨‍💻 Author
- **Omar Gamal**  
  Electronics & Communication Engineering Student  
  Egypt-Japan University of Science & Technology  

---

## 📜 License
This project is licensed under the MIT License – feel free to use, modify, and share.
