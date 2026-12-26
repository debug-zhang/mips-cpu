# MIPS CPU

<!-- no-claude-badge:start -->
[![Anthropic Claude: Opted Out](https://img.shields.io/badge/Anthropic_Claude-Opted_Out-dc2626.svg)](./CLAUDE.md)
<!-- no-claude-badge:end -->

This is a MIPS32 CPU implemented in Verilog.

## Features

- 5-stage pipline
- forwarding & stalling
- branch delay slot

## Software
- Xilinx ISE
- MARS (MIPS32 assemble simulator)
- Logisim (interactive circuits simulator)

## Instruction Set

- MIPS32 instructions
  - CPU Arithmetic Instructions 14
    - ADD
    - ADDI
    - ADDIU
    - ADDU
    - DIV
    - DIVU
    - MULT
    - MULTU
    - SLT
    - SLTI
    - SLTIU
    - SLTU
    - SUB
    - SUBU
  - CPU Branch and Jump Instructions 10
    - BEQ
    - BGEZ
    - BGTZ
    - BLEZ
    - BLTZ
    - BNE
    - J
    - JAL
    - JALR
    - JR
  - CPU Instruction Control Instructions 1
    - NOP
  - CPU Load, Store, and Memory Control Instructions 8
    - LB
    - LBU
    - LH
    - LHU
    - LW
    - SB
    - SH
    - SW
  - CPU Logical Instructions 8
    - AND
    - ANDI
    - OR
    - ORI
    - XOR
    - XORI
    - NOR
    - LUI
  - CPU Insert/Extract Instructions 0
  - CPU Move Instructions 4
    - MFHI
    - MFLO
    - MTHI 
    - MTLO
  - CPU Shift Instructions 6
    - SLL
    - SRL
    - SRA
    - SLLV
    - SRLV
    - SRAV
  - CPU Trap Instructions 0
  - Obsolete1 CPU Branch Instructions 0
  - FPU and cop2 not included
  - Privileged Instructions 0
  - EJTAG Instructions 0

stay tuned...

## License

This project is licensed under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE).
