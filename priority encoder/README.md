# 4-to-2 Priority Encoder Using Verilog HDL

## Description

This project implements a 4-to-2 Priority Encoder using Verilog HDL. Unlike a standard encoder, a priority encoder can handle multiple active inputs simultaneously by assigning priority to each input. In this design, input I3 has the highest priority, followed by I2, I1, and I0.

## Priority Order

I3 > I2 > I1 > I0

## Truth Table

| I3 | I2 | I1 | I0 | Valid | Output |
|----|----|----|----|-------|--------|
|0|0|0|0|0|00|
|0|0|0|1|1|00|
|0|0|1|X|1|01|
|0|1|X|X|1|10|
|1|X|X|X|1|11|

## Project Files

- src/priority_encoder.v
- tb/priority_encoder_tb.v
- sim/priority_encoder.vcd

## Tools

- Icarus Verilog
- GTKWave

## Compilation

iverilog -o priority_encoder src/priority_encoder.v tb/priority_encoder_tb.v

## Simulation

vvp priority_encoder

## Waveform

gtkwave priority_encoder.vcd