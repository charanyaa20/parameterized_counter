# Parameterized Up/Down Counter

A simple, parameterized up/down counter written in Verilog (`rtl/counter.v`) with configurable bit width (`WIDTH`), active-low reset, enable hold, and a terminal count (`tc`) flag.

## Simulation
Simulated with a Verilog testbench (`tb/tb_counter.v`) and verified with waveforms (`docs/waveform.png`) for counting up, counting down, enable hold, and wrap-around.

![Waveform](docs/waveform.png)
