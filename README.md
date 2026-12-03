
# 4-Bit ALU Design Using Verilog HDL

## Project Overview
This project implements a 4-bit Arithmetic Logic Unit (ALU)
using Verilog HDL.

The ALU performs arithmetic and logical operations based on
a 3-bit select signal.

## Features
- 4-bit inputs A and B
- Addition
- Subtraction
- AND operation
- OR operation
- XOR operation
- NOT operation
- Left shift
- Right shift
- Carry output
- Zero flag

## Tools Used
- Verilog HDL
- Icarus Verilog
- GTKWave

## Files
- alu.v: ALU design
- alu_tb.v: Testbench
- simulation_results.txt: Simulation output

## Simulation
Compile using:

iverilog -o alu_sim alu.v alu_tb.v

Run:

vvp alu_sim

View waveform:

gtkwave alu.vcd

## Learning Outcomes
- Combinational logic design
- Verilog case statements
- Arithmetic and logical operations
- Testbench development
- RTL simulation and debugging
