# 4-to-1 Multiplexer Using Verilog

## Description

This project implements a **4-to-1 Multiplexer (MUX)** using Verilog HDL.

A multiplexer is a combinational circuit that selects one input from multiple inputs and sends the selected input to the output.

## Inputs

* `I[3:0]` – Four input signals
* `S[1:0]` – Two select lines

## Output

* `Y` – Selected output

## Working

The select lines determine which input is connected to the output.

| Select `S` | Output `Y` |
| ---------- | ---------- |
| `00`       | `I[0]`     |
| `01`       | `I[1]`     |
| `10`       | `I[2]`     |
| `11`       | `I[3]`     |

## Example

For:

```text
I = 1010
```

The output is:

```text
S = 00 → Y = 0
S = 01 → Y = 1
S = 10 → Y = 0
S = 11 → Y = 1
```

## Tools Used

* Verilog HDL
* Xilinx Vivado
* ModelSim / Icarus Verilog

## Files

* `mux_4to1.v` – Verilog design code
* `mux_4to1_tb.v` – Testbench
* `README.md` – Project documentation

## Result

The 4-to-1 multiplexer successfully selects one of the four input signals based on the select lines.

## Author

**GOLLA PAVANI**
