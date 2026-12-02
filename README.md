# Tiny RISC-V Core (Single-Cycle, 5-State Multi-Cycle & RV32C)

A custom 32-bit RISC-V processor system implemented from scratch in **VHDL-2008**, supporting both **single-cycle** and **5-state FSM multi-cycle** datapaths alongside a **16-to-32-bit RV32C compressed instruction decompressor** and **memory-mapped GPIO**. Verified with ModelSim-Altera VHDL testbenches and synthesized in Intel Quartus Prime 20.1.1 targeting the **Intel MAX 10 (`10M50DAF484C7G`)** FPGA.

---

## Architecture Overview

![Tiny RISC-V Core Block Diagram](docs/architecture_block_diagram.svg)

### Multi-Cycle FSM State Transitions (`MulticycleCPU.vhd`)

```mermaid
stateDiagram-v2
    [*] --> sIF
    sIF: sIF (Fetch & PC+4)
    sID: sID (Decode, RegRead & Imm)
    sEX: sEX (ALU Execute / Branch)
    sMEM: sMEM (Data Memory lw/sw)
    sWB: sWB (Register Write-Back)

    sIF --> sID
    sID --> sEX
    sEX --> sMEM: MemRead or MemWrite
    sEX --> sWB: R-type / addi
    sEX --> sIF: Branch / others
    sMEM --> sWB: lw (ResSrc = 1)
    sMEM --> sIF: sw
    sWB --> sIF
```

---

## Implemented Modules

| File | Description |
| :--- | :--- |
| `SingleCycleCPU.vhd` | Single-cycle RV32I-subset processor top-level with LED/button GPIO ports |
| `MulticycleCPU.vhd` | 5-state FSM (`sIF`, `sID`, `sEX`, `sMEM`, `sWB`) multi-cycle processor with registered datapath (`IR`, `MDR`, `A_reg`, `B_reg`, `ALUOut`, `MemAddr_reg`) |
| `Decompressor.vhd` | Combinational 16-bit to 32-bit RV32C compressed instruction expander (Quadrants `00`, `01`, `10`, with `is_compressed_out`, `valid_out`, `illegal` flags) |
| `MainControl.vhd` | Primary opcode/funct3 decoder (`R-type`, `addi`, `lw`, `sw`, `beq`, `bne`) |
| `ALUControl.vhd` & `ALUextended.vhd` | ALU operation decoder and 32-bit ALU with `Zero` branch flag |
| `RegFile.vhd` & `ProgramCounter.vhd` | 32x32-bit register file (`x0` zero-wired) and PC register |
| `InstructionMemory.vhd`, `DataMemory.vhd`, `GPIO.vhd` | Instruction ROM, synchronous-write data RAM, and memory-mapped LED/button I/O |
| `R_Type_CPU.vhd` | Early R-type datapath milestone |

### Supported Instruction Subsets
- **RV32I Base Subset (`MainControl.vhd`):** R-type ALU ops (`0110011`), `addi` (`0010011`), `lw` (`0000011`), `sw` (`0100011`), `beq` & `bne` (`1100011`).
- **RV32C Compressed Decompressor (`Decompressor.vhd`):** Quadrant 0 (`c.addi4spn`, `c.lw`, `c.sw`), Quadrant 1 (`c.addi`/`c.nop`, `c.jal`, `c.li`, `c.addi16sp`, `c.slli`, `c.ebreak`/`c.jr`/`c.mv`, `c.j`, `c.beqz`/`c.bnez`), Quadrant 2 (`c.slli`, `c.lwsp`, `c.swsp`, `c.mv`/`c.add`).

---

## Verification & Synthesis

- **Simulation Tool:** ModelSim-Altera (VHDL) via Intel Quartus NativeLink
- **Synthesis Tool & Device:** Intel Quartus Prime 20.1.1 Lite Edition — **MAX 10 (`10M50DAF484C7G`)**
- **Testbenches Included:**
  - `SingleCycleCPU.vht` — 40-cycle execution trace (`10 ns` clock period) verifying ALU result and GPIO LED write (`RESULT = 42` -> `LEDS = 42`)
  - `MultiCycleCPU.vht` — 30-cycle state-by-state trace (`50 MHz` / `20 ns` clock period) verifying `addi`, R-type, `sw`, and `lw` across `sIF`/`sID`/`sEX`/`sMEM`/`sWB`
  - `Decompressor.vht` — Stimulus vector suite verifying 16-to-32-bit expansion and illegal-instruction detection
- Full recorded ModelSim logs are available in [docs/Transcript_Testbenches.pdf](docs/Transcript_Testbenches.pdf).

![ModelSim Simulation Waveform Trace](docs/simulation_waveform.svg)
