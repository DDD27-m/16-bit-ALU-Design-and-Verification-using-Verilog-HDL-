# 16-bit-ALU-Design-and-Verification-using-Verilog-HDL
# 16-bit ALU Verification using Verilog HDL

A learning project where I studied and simulated a 16-bit 
Arithmetic Logic Unit (ALU) in Verilog HDL using EDA Playground.

## What I Learned
- How ALU datapath works in digital hardware
- Verilog HDL syntax — modules, always blocks, case statements
- How status flags (Zero, Carry, Overflow, Negative) are generated
- How to write and run a self-checking testbench
- Serial protocol concepts and FSM-based design

## Simulation Result
![Testbench Output](simulation_output.png)

PASSED: 21 / FAILED: 0  
ALL TESTS PASSED!

## Operations Covered

| Opcode | Operation |
|--------|-----------|
| 0000   | ADD       |
| 0001   | SUB       |
| 0010   | MUL       |
| 0011   | AND       |
| 0100   | OR        |
| 0101   | XOR       |
| 0110   | NOT       |
| 0111   | SHL       |
| 1000   | SHR       |
| 1001   | NAND      |
| 1010   | NOR       |
| 1011   | XNOR      |
| 1100   | SLT       |
| 1101   | SGT       |
| 1110   | SEQ       |
| 1111   | PASS      |

## Status Flags

| Flag     | Description                 |
|----------|-----------------------------|
| Zero     | High when result = 0        |
| Carry    | High on unsigned overflow   |
| Overflow | High on signed overflow     |
| Negative | High when MSB = 1           |

## Tools Used
- Language  : Verilog HDL
- Simulator : Icarus Verilog 12.0
- Platform  : EDA Playground

## How to Run
1. Go to edaplayground.com
2. Paste design.sv in left panel
3. Paste testbench.sv in right panel
4. Select Icarus Verilog 12.0
5. Click Run

## Author
Divya Dharsini D  
ECE Student — KPR Institute of Engineering and Technology  
LinkedIn: linkedin.com/in/divya-dharsini-d-6a9369248
