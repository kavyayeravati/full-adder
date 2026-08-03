# Full Adder using Verilog

## Overview
This project implements a 1-bit Full Adder in Verilog HDL.

## Files

- full_adder.v
- full_adder_tb.v
- README.md

## Inputs

- A
- B
- Cin

## Outputs

- Sum
- Cout

## Truth Table

| A | B | Cin | Sum | Cout |
|---|---|-----|-----|------|
|0|0|0|0|0|
|0|0|1|1|0|
|0|1|0|1|0|
|0|1|1|0|1|
|1|0|0|1|0|
|1|0|1|0|1|
|1|1|0|0|1|
|1|1|1|1|1|

## Compile

```bash
iverilog -o fulladder full_adder.v full_adder_tb.v
```

## Run

```bash
vvp fulladder
```

## Tools Used

- Verilog HDL
- Visual Studio Code
- Icarus Verilog
- Git
- GitHub