# In-Memory Computing Enabled RISC-V SoC

### Architecture, AXI4-Lite Integration and Performance Evaluation on FPGA

![Platform](https://img.shields.io/badge/FPGA-Nexys%20A7--100T-blue)
![ISA](https://img.shields.io/badge/ISA-RV32I-green)
![Bus](https://img.shields.io/badge/Bus-AXI4--Lite-orange)
![Clock](https://img.shields.io/badge/Clock-100%20MHz-red)

A 32-bit **RV32I 5-stage pipelined RISC-V core** and an **Ambit-style in-memory (PIM) accelerator**, connected by an **AXI4-Lite** bus and implemented on the **Digilent Nexys A7-100T** (Artix-7 XC7A100T) at **100 MHz**. Software on the core drives the in-memory array through memory-mapped registers, and the board measures CPU-loop cycles against PIM cycles.

**Team ECE_47 | REVA University | Guide: Dr. Dilna U**

| Roll No. | Name |
|----------|------|
| R23EN001 | A M Preksha |
| R23EN013 | Aditya S K |
| R23EN147 | Shrisai Aski |
| R23EN148 | Shrishail G Biradar |

---

## Overview

Bulk bitwise operations (AND, OR, XOR on large rows) spend most of their time and energy moving data between the processor and memory. Ambit-style in-memory computing performs the operation inside the memory array:

- Activating **three rows at once** gives the bitwise **majority**.
- Majority with a row of 0s gives **AND**; with a row of 1s gives **OR**.
- A **dual-contact cell** gives **NOT**, and **RowClone** copies rows.

This project integrates that idea with a real CPU and a standard bus, and measures it on hardware.

> **Scope note:** the PIM array is a **digital emulation** of Ambit in FPGA memory. It follows the Ambit command sequences but is not real DRAM. The ~32x performance and ~35x energy figures belong to the Ambit paper on real DRAM, not to this project.

## Architecture

```text
RV32I core --> AXI4-Lite master --> AXI4-Lite crossbar --+--> Data RAM        0x0000_0000
(IF ID EX MEM WB)  (stalls MEM)     (address decode)      +--> PIM accelerator 0x5000_0000
forwarding + hazard unit                                  +--> GPIO / timer    0x6000_0000
```

- **Core:** forwarding (EX/MEM and MEM/WB), load-use stall, branch/jump flush. Instruction memory is local BRAM, so fetch never uses the bus.
- **AXI4-Lite master:** a state machine (IDLE, WRITE, WAIT_B, READ, WAIT_R) that freezes the pipeline during a transfer.
- **PIM accelerator:** 32 rows x 128 bits (data rows, temporary rows, constant rows C0/C1, dual-contact row), a sequencer that turns each command into AAP steps (activate, activate, precharge), and one pipeline register stage to meet 100 MHz timing.

### PIM operations

| Operation | AAP steps |
|-----------|-----------|
| COPY | 1 |
| AND | 4 |
| OR | 4 |
| NOT | 2 |
| NAND | 6 |
| NOR | 6 |
| XOR | 10 |
| XNOR | 10 |
| SET0 | 1 |
| SET1 | 1 |
| MAJ | 4 |

In-array latency = (AAP steps x cycles per step) + 2.

### Memory map

| Address | Block |
|---------|-------|
| `0x0000_0000` | Data RAM (BRAM) |
| `0x5000_0000` | PIM accelerator registers |
| `0x6000_0000` | GPIO and cycle timer |

PIM registers (offset): `0x00` CTRL/STATUS, `0x04` OP, `0x08` DST, `0x0C` SRCA, `0x10` SRCB, `0x14` SRCC, `0x18` ROW_SEL, `0x1C` WORD_SEL, `0x20` DATA, `0x24` LAT, `0x28` AAPS, `0x2C` TOT_OPS, `0x30` TOT_AAPS, `0x34` INFO, `0x38` COUNT, `0x3C` SUB_SEL.

GPIO registers (offset): `0x00` LED, `0x04` SW, `0x08` HEX, `0x0C` RES, `0x10` CYCLE, `0x14` BTN.

### Programming model

1. Write the operand rows into the PIM array.
2. Write `OP`, `DST`, `SRCA`, `SRCB`.
3. Write `START`.
4. Poll `STATUS.done`.
5. Read the result row.

## Results

Measured on the Nexys A7-100T with the free-running GPIO cycle counter (128-bit rows):

| Operation | CPU loop (cycles) | PIM (cycles) | Speedup |
|-----------|-------------------|--------------|---------|
| AND | 198 | 56 | about 3.5x |
| XOR | 198 | 83 | about 2.4x |

- Timing: **WNS +0.014 ns at 100 MHz** (thin margin).
- Verification: **554 checks passed** in the PIM register-level testbench.
- The speedup is for the **operation only**. Loading rows over AXI4-Lite costs extra, so one isolated operation can be slower end to end. The benefit appears when data stays in the PIM array and operations are chained.

## Repository structure

```text
rtl/           Verilog: core, hazard and forwarding units, AXI4-Lite master,
               crossbar, GPIO, PIM subarray, sequencer, MMIO, FPGA top
tb/            Testbenches
sw/            Assembly programs and linker script
sim/           Board-behaviour simulation and memory models
constraints/   nexys_soc.xdc
scripts/       build_soc.tcl, program.tcl
```

## Getting started

**Requirements:** Icarus Verilog (OSS CAD Suite), Vivado (tested with 2025.2), Python 3, Git. A RISC-V GCC is needed only to rebuild the `.hex` programs.

**Simulate**

```powershell
iverilog -g2012 -o soc.vvp (Get-ChildItem rtl\*.v).FullName tb\tb_soc.v
vvp soc.vvp
```

**Build the bitstream**

```powershell
vivado -mode batch -source scripts/build_soc.tcl
```

**Program the board**

```powershell
vivado -mode batch -source scripts/program.tcl
```

Wait for `PROGRAMMED OK`.

## Board demo

| Switches | Operation |
|----------|-----------|
| SW0 up, others down | AND |
| SW2 and SW1 up, SW0 down | XOR |

Press **CPU RESET** after changing the switches. The 7-segment display shows **CPU cycles on the left four digits** and **PIM cycles on the right four digits**, for example `0198 0056` for AND.

The board uses fixed test data; only the operation is chosen with the switches.

## Future work

- M-extension, caches, branch predictor
- AXI4 bursts and arbitration
- Multi-subarray PIM and on-chip data staging to remove the row-load overhead
- UART console and host-selectable operands

## References

1. V. Seshadri et al., "Ambit: In-Memory Accelerator for Bulk Bitwise Operations Using Commodity DRAM Technology," MICRO 2017.
2. F. Gao, G. Tziantzioulis, D. Wentzlaff, "ComputeDRAM: In-Memory Compute Using Off-the-Shelf DRAMs," MICRO 2019.
3. V. Seshadri et al., "RowClone: Fast and Energy-Efficient In-DRAM Bulk Data Copy and Initialization," MICRO 2013.
4. J. Gomez-Luna et al., "Benchmarking a New Paradigm: Experimental Analysis and Characterization of a Real Processing-in-Memory System," IEEE Access, 2022.
