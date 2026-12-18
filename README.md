# In-Memory Computing Enabled RISC-V SoC

**Architecture, AXI4-Lite Integration and Performance Evaluation on FPGA**

A 32-bit **RV32I 5-stage pipelined RISC-V core** and an **Ambit-style in-memory (PIM) accelerator**, connected through an **AXI4-Lite** bus and implemented on the **Digilent Nexys A7-100T** (Artix-7 XC7A100T) at **100 MHz**. Software running on the core drives the in-memory array through memory-mapped registers, and the board measures CPU-loop cycles against PIM cycles.

> **Team ECE_47** | REVA University | Guide: Dr. Dilna U
> A M Preksha (R23EN001) · Aditya S K (R23EN013) · Shrisai Aski (R23EN147) · Shrishail G Biradar (R23EN148)

---

## Why this project

Bulk bitwise work (AND, OR, XOR over large rows) spends most of its time and energy moving data between processor and memory. Ambit-style in-memory computing performs the operation **inside the memory array**: activating three rows at once gives the bitwise majority, which becomes AND (with a row of 0s) or OR (with a row of 1s), and a dual-contact cell gives NOT. This project integrates that idea with a real CPU and a standard bus, and measures it on hardware.

> **Honest scope:** the PIM array is a **digital emulation** of Ambit in FPGA memory. It follows the Ambit command sequences (RowClone, triple-row activate, dual-contact NOT) but is not real DRAM. The ~32x performance / ~35x energy figures belong to the Ambit paper on real DRAM, not to this project.

## Architecture

```
 +--------------------+     +---------------+     +------------------------+
 | RV32I 5-stage core |---->| AXI4-Lite     |---->| Crossbar + addr decode |
 | IF ID EX MEM WB    |     | master (FSM)  |     +-----------+------------+
 | forwarding, hazard |     | stalls MEM    |       |         |          |
 +--------------------+     +---------------+       v         v          v
                                              Data RAM   GPIO/timer   PIM accelerator
                                             0x0000_0000 0x6000_0000  0x5000_0000
```

**Core:** forwarding (EX/MEM, MEM/WB), load-use stall, branch/jump flush. Instruction memory is local BRAM, so fetch never uses the bus.

**PIM accelerator:** 32 rows x 128 bits (constant rows C0/C1, dual-contact row, temporary rows, data rows), a sequencer that expands each command into AAP steps (activate-activate-precharge), and one pipeline register stage for 100 MHz timing.

| Op | Code | AAP steps | Op | Code | AAP steps |
|----|------|-----------|----|------|-----------|
| COPY | 0 | 1 | XOR | 6 | 10 |
| AND | 1 | 4 | XNOR | 7 | 10 |
| OR | 2 | 4 | SET0 | | 1 |
| NOT | 3 | 2 | SET1 | | 1 |
| NAND | 4 | 6 | MAJ | | 4 |
| NOR | 5 | 6 | | | |

In-array latency = (AAP steps x cycles per step) + 2.

### Memory map

| Address | Block |
|---------|-------|
| `0x0000_0000` | Data RAM (BRAM) |
| `0x5000_0000` | PIM accelerator registers |
| `0x6000_0000` | GPIO / cycle timer |

**PIM registers (offset):** `0x00` CTRL/STATUS, `0x04` OP, `0x08` DST, `0x0C` SRCA, `0x10` SRCB, `0x14` SRCC, `0x18` ROW_SEL, `0x1C` WORD_SEL, `0x20` DATA, `0x24` LAT, `0x28` AAPS, `0x2C` TOT_OPS, `0x30` TOT_AAPS, `0x34` INFO, `0x38` COUNT, `0x3C` SUB_SEL.

**GPIO registers:** `0x00` LED, `0x04` SW, `0x08` HEX, `0x0C` RES, `0x10` CYCLE, `0x14` BTN.

### Programming model

1. Write operand rows into the PIM array.
2. Write `OP`, `DST`, `SRCA`, `SRCB`.
3. Write `START`.
4. Poll `STATUS.done`.
5. Read the result row.

## Results

Measured on the Nexys A7-100T with the free-running GPIO cycle counter (128-bit rows):

| Operation | CPU loop (cycles) | PIM (cycles) | Speedup (operation only) |
|-----------|-------------------|--------------|--------------------------|
| AND | 198 | 56 | ~3.5x |
| XOR | 198 | 83 | ~2.4x |

- Timing closure: **WNS +0.014 ns at 100 MHz** (thin margin).
- PIM register-level regression: **554 checks passed**.
- **Caveat:** these are operation-only numbers. Loading rows over AXI4-Lite costs extra, so end-to-end a single operation can be slower than the CPU. The benefit appears when data stays in the PIM array and operations are chained.
- Utilization and power reports are generated into `reports/` by the build script.

## Repository layout

```
rtl/           Verilog: core, hazard/forwarding, AXI4-Lite master/crossbar/GPIO,
               PIM subarray, sequencer, MMIO, AXI slave, 7-segment driver, FPGA top
tb/            Testbenches (ALU, regfile, decoder, hazards, AXI master, SoC, PIM MMIO)
sw/            Assembly programs (Fibonacci, board demo) and linker script
sim/           Board-behaviour simulation (PowerShell + Icarus), memory models
constraints/   nexys_soc.xdc (clock, reset, LEDs, switches, 7-segment)
scripts/       build_soc.tcl (synth + implement + bitstream), program.tcl
```

## Getting started

**Tools:** Icarus Verilog (e.g. OSS CAD Suite), Vivado (tested with 2025.2), Python 3, Git. A RISC-V GCC is only needed to rebuild the `.hex` programs; prebuilt hex files are included.

### Simulate

```powershell
# from the OSS CAD Suite environment
iverilog -g2012 -o soc.vvp (Get-ChildItem rtl\*.v).FullName tb\tb_soc.v
vvp soc.vvp
```

Board-behaviour simulation with a chosen operation:

```powershell
cd sim
.\board_sim.ps1 -Op XOR
```

### Build the bitstream

```powershell
$env:Path += ";C:\AMDDesignTools\2025.2\Vivado\bin"
vivado -mode batch -source scripts/build_soc.tcl
```

The script prints `WNS (ns) = ...` and the bitstream path, and writes reports to `reports/`.

### Program the board

```powershell
vivado -mode batch -source scripts/program.tcl
```

Wait for `PROGRAMMED OK`.

## Board demo

| Switch | Operation |
|--------|-----------|
| SW0 up (others down) | AND |
| SW2 + SW1 up, SW0 down | XOR |

The switches select the operation code (AND = 1, XOR = 6, ...), so the other operations use the other switch combinations; see `sw/board_demo_sw.S`. Press **CPU RESET** after changing switches. The 7-segment display shows **CPU cycles (left four digits)** and **PIM cycles (right four digits)**, e.g. `0198 0056` for AND. The same values appear on LEDs and the PIM cycle count on LEDs 15:8.

> The board uses fixed test data; only the operation is chosen with the switches. There is no UART in this design.

## Roadmap

- M-extension, caches, branch predictor
- AXI4 bursts and arbitration
- Multi-subarray PIM and on-chip data staging to remove row-load overhead
- UART/console and selectable operands from the host

## References

1. V. Seshadri et al., "Ambit: In-Memory Accelerator for Bulk Bitwise Operations Using Commodity DRAM Technology," MICRO 2017.
2. F. Gao, G. Tziantzioulis, D. Wentzlaff, "ComputeDRAM: In-Memory Compute Using Off-the-Shelf DRAMs," MICRO 2019.
3. V. Seshadri et al., "RowClone: Fast and Energy-Efficient In-DRAM Bulk Data Copy and Initialization," MICRO 2013.
4. J. Gomez-Luna et al., "Benchmarking a New Paradigm: Experimental Analysis and Characterization of a Real Processing-in-Memory System," IEEE Access 2022.

Full reference list with links is in the project report/slides.

## License

Add a license of your choice (MIT is a common default for academic RTL projects).
