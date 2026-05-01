<h1 align="center"> RISC-V RV32I Processor - Verilog RTL to GDSII (OpenROAD Flow) </h1>

<p align="center">
<img src="https://img.shields.io/badge/ISA-RV32I-blue?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Architecture-Single%20Cycle-orange?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Language-Verilog-green?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Platform-Sky130HD-purple?style=for-the-badge"/>
</p>

<p align="center">
<img src="https://img.shields.io/badge/Flow-OpenROAD-success?style=flat-square"/>
<img src="https://img.shields.io/badge/Stage-RTL%20to%20GDS-blue?style=flat-square"/>
<img src="https://img.shields.io/badge/Type-Processor%20Core-informational?style=flat-square"/>
</p>

---

<p align="center">
Implementation of a <b>RISC-V RV32I Processor</b> using Verilog RTL, integrated with the <b>OpenROAD Flow</b> for complete ASIC design (Synthesis → Placement → Routing → Signoff).
</p>

---

# Processor Architecture

<img width="1319" height="706" alt="image" src="https://github.com/user-attachments/assets/bd0a6f36-8fd1-452d-a3ef-d20a7b71fac0" />

- Program Counter (PC) generates instruction address
- Instruction is fetched from ROM
- Controller decodes instruction
- Register File provides operands
 - ALU performs arithmetic/logic operations
- Data Memory handles load/store
- Write-back updates registers

---

# Datapath Flow

```mermaid
flowchart LR
    PC --> ADD4[PC + 4]
    PC --> IMM_ADD[PC + Immediate]
    REG1 --> ALU
    REG2 --> ALU
    IMM --> ALU
    ALU --> RESULT
    RESULT --> REGFILE
```

- Supports PC+4 and PC+Immediate updates
- ALU handles arithmetic, logic, comparison
- Immediate generator supports all RV32I formats
- Multiplexers control operand selection

---

# Control Unit

```mermaid
flowchart LR
    OPCODE --> MAINDEC[Main Decoder]
    FUNCT --> ALUDEC[ALU Decoder]
    MAINDEC --> CONTROL_SIGNALS
    ALUDEC --> ALU_CONTROL
```

- Main Decoder generates high-level control signals
- ALU Decoder generates ALU-specific operations
- Supports: ```[ R-type, I-type ,Load/Store, Branch, Jump (JAL/JALR), LUI / AUIPC ]```

---

# Supported Instructions
## Arithmetic & Logic
- ADD, SUB
 - AND, OR, XOR
- SLT, SLTU
## Immediate Instructions
- ADDI, ORI, ANDI, XORI
- SLTI, SLTIU
## Shift Operations
- SLL, SRL, SRA
- SLLI, SRLI, SRAI
## Memory Operations
- LW, LH, LB
- SW, SH, SB
## Control Flow
- BEQ, BNE, BLT, BGE
- JAL, JALR

---

# ALU Operations
```mermaid
flowchart LR
    A --> ALU
    B --> ALU
    ALU --> RESULT
    ALU --> ZERO
```

- Arithmetic: Add/Sub
- Logical: AND, OR, XOR
- Comparison: SLT, SLTU
- Shift handled via dedicated shifter

---

# Memory Architecture
```mermaid
flowchart LR
    CPU --> DMEM
    DMEM --> RAM0
    DMEM --> RAM1
    DMEM --> RAM2
    DMEM --> RAM3 
```
- Harvard Architecture
- Instruction Memory (ROM)
- Data Memory split into multiple banks
- Supports byte, halfword, and word accesses

---

# Register File
- 32 Registers (x0–x31)
- x0 is hardwired to 0
- Dual read ports, single write port
- Synchronous write, combinational read

---

# Outputs

## Final GUI

<img width="1919" height="1023" alt="image" src="https://github.com/user-attachments/assets/bf8cf041-c2db-4c0d-9002-893c2eb59cc3" />

## CTS

<img width="1919" height="1020" alt="image" src="https://github.com/user-attachments/assets/b9470b25-e810-452e-8aee-c0cca06f4d55" />

## Klayout

<img width="1919" height="1019" alt="image" src="https://github.com/user-attachments/assets/4dd17c00-1d36-49b3-afdf-336829caec6e" />

## Reports

- **Synthesis Report**
  - Cell count        : finish__design__instance__count__stdcell: 7239
  - Area utilization  : finish__design__instance__utilization": 0.517899

- **Timing Reports**
  - Worst Slack (Setup/Hold)  
    - finish__timing__setup__ws : -0.0287397
    - "finish__timing__hold__ws : 0.655148
  - Total Negative Slack (TNS)  
    - finish__timing__setup__tns : -0.0336486
    - finish__timing__hold__tns : 0


- **CTS Report**
  - Buffer count  : finish__design__instance__count__class:clock_buffer : 129
  - Clock skew  
    - finish__clock__skew__setup : 0.0478445
    - finish__clock__skew__hold : 0.0478445

- **Routing Report**
  - DRC violations  
    - finish__flow__warnings__count : 0
    - finish__flow__errors__count : 0
    - finish__flow__warnings__type_count : 0

---

## Key Metrics (Post-Layout)

- Standard Cell Area ≈ **72351.9 µm²**  
- Total Cells ≈ **~18.8K**  
- Clock Period = **7.55 ns (~131 MHz)**  
- Setup Slack ≈ **-0.02 ns**  
- Hold Slack ≈ **-0.655 ns**  
- DRC Violations = **0**  

---

<p align="center"><b> This project demonstrates a complete ASIC design flow of a RISC-V processor from RTL to GDSII, making it highly suitable for VLSI and backend engineering roles. </b></p> 

---
