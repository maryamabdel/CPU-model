# Basic Computer — Logisim CPU Project

A custom CPU built in **Logisim** for the CSEN/CSIS 402 (Computer Organization and Systems Programming) course project at the German University in Cairo. The design implements a simplified "basic computer" architecture — including a memory system, an ALU, a register set, a common data bus, and a control unit with a sequence counter — capable of executing a small custom instruction set.

## Overview

The project was built in two milestones:

- **Milestone 1 — Datapath:** memory, registers, ALU, and the common bus.
- **Milestone 2 — Control Unit:** decoders, sequence counter, and control logic to fetch and execute a defined instruction program.

## Architecture

### Memory
- 256 x 16-bit word RAM
- Address lines driven by the Address Register (AR)
- Input/output lines connected to the common bus

### Registers
- **DR** — Data Register
- **TR** — Temporary Register
- **AR** — Address Register
- **AC** — Accumulator
- **PC** — Program Counter (implemented as a counter)
- **IR** — Instruction Register (not implemented as a counter)

Each register has a load-enable control to determine whether it updates from the bus. Since the base Logisim registers don't provide combined load/increment/clear behavior, custom register circuits (with a synchronized clear via a D flip-flop) were built to support this.

### ALU
2-input arithmetic/logic unit operating on values from DR (A) and AC (B):

| C2 C1 C0 | Function            |
|----------|----------------------|
| 001      | Transfer A           |
| 010      | Add: A + B           |
| 011      | Subtract: A − B      |
| 100      | Multiply: A × B      |
| 101      | Divide: A / B        |
| 110      | Complement A         |
| 111      | XOR: A XOR B         |

### Common Bus
All components communicate over a shared bus, selected via 3 control lines (S2 S1 S0):

| S2 S1 S0 | Source |
|----------|--------|
| 001      | Memory |
| 010      | AR     |
| 011      | PC     |
| 100      | DR     |
| 101      | AC     |
| 110      | IR     |
| 111      | TR     |

### Control Unit
- Sequence counter drives timing states (T0, T1, T2...)
- All instructions begin execution at **T3** (no indirect addressing implemented)
- Decoders and gating logic generate load, clear, increment, bus-select, and ALU-select signals for every timing step
- All unused control signals are held at 0 to guarantee stable execution

## Instruction Set

Instruction format: bits 12–15 = opcode, bits 4–11 = address field.

| Mnemonic | Description                     |
|----------|----------------------------------|
| LDA      | Load AC from memory              |
| STA      | Store AC to memory                |
| ADD      | Add memory value to AC            |
| ISZ      | Increment memory, skip if zero    |
| BUN      | Branch unconditionally            |
| DIV      | AC ← AC / M (custom, reuses BSA opcode) |
| XOR      | AC ← AC XOR M (custom, reuses AND opcode) |

`DIV` and `XOR` are custom instructions added on top of the standard basic-computer set, repurposing the unused BSA and AND opcodes respectively.

## Sample Program

```
ORG 0
LOP, LDA A
     XOR B
     ADD A
     STA A
     LDA A
     DIV B
     ADD C
     STA C
     ISZ i
     BUN LOP
     HLT
A,   DEC 15
B,   DEC 5
C,   DEC 0
i,   DEC -3
```

Equivalent high-level logic:

```c
int A, B, C, i;
for (i = 0; i < 3; i++) {
    A += A XOR B;
    C += A / B;
}
```

**Expected output:** `A = 101`, `C = 35` (with initial values A = 15, B = 5, C = 0).

## Repository Contents

- Logisim circuit file(s)
- Memory contents (`.txt`)
- Report detailing RTLs, timing diagrams (T0–Tn), and control signal logic for each instruction
- Team/member information

## Tools Used

- [Logisim](http://www.cburch.com/logisim/) — digital logic circuit simulator

## Notes

- Counter register clear signals in Logisim are asynchronous; a D flip-flop was added to synchronize CLR signals with the clock edge.
- Tunnels were used to reduce wire clutter within individual circuits (note: tunnels do not connect across separate circuits).
