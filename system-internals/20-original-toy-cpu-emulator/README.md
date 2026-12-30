# 20. Original Toy CPU Emulator

Build an emulator (a program acting as a processor) for a small invented CPU, with a debugger. It shows how a computer runs machine code.

**Time:** about 14–20 hours

Before you start, you should know hexadecimal bytes and wrapping 8-bit arithmetic.

## What to build

- State: registers A and X, program counter PC, flags Z and C, 256 bytes of memory, all starting at 0.
- Run the instructions below; `n` is a number and `a` an address. Both are 1 byte. Arithmetic wraps modulo 256. `a+X` also wraps.

| Hex, name | Effect | Flags set |
| :--- | ---: | ---: |
| `10 n` LDI, `11 a` LDA | A = n, or memory[a] | Z |
| `12 n` LDXI | X = n | none |
| `13` INX | X = X+1 | Z (of X) |
| `20 n` ADI, `21 a` ADD | A = A+operand | Z, C (carry) |
| `22 a` SUB | A = A−memory[a] | Z, C (borrow) |
| `24 a` ADDX | A = A+memory[a+X] | Z, C (carry) |
| `30 a` STA, `31 a` STAX | store A at a, or a+X | none |
| `32 a` CPX | compare X with memory[a] | Z (if equal) |
| `40 a` JMP | PC = a | none |
| `41 a` JZ, `42 a` JNZ | jump if Z=1, or Z=0 | none |
| `43 a` JC, `44 a` JNC | jump if C=1, or C=0 | none |
| `50` OUT | append A to output | none |
| `FF` HLT | stop, with PC just past it | none |

- Faults: `bad opcode`, `missing operand` (operand would be past 255), `bad pc` (PC reaches 256), `step limit` (after 10000 instructions). Report PC; a faulting instruction changes nothing.
- Debugger: `load ADDRESS BYTES`, `step`, `run`, `break a`, `regs`, `mem a count`. `run` stops before a breakpoint; running again continues past it.

## Sample program

Load at `00`:

```text
12 00 10 00 30 90 30 91 11 90 24 81 30 90 44 16 11 91
20 01 30 91 13 32 80 42 08 11 91 50 11 90 50 FF
```

Load at `80`: `06 C8 64 FF 01 00 96` (a count, then six values).

## Build and check

Values below are hex.

1. `step` four times: PC=08, A=00, X=00, Z=1, and `mem 90 2` shows `00 00`.
2. `run` to the halt: output `02 C2` (the 16-bit sum 706), PC=22, A=C2, X=06, Z=0, C=0, 57 instructions in total.
3. Reload, `break 16`, then `run` four times. (A, X) is (C8,00), (01,01), (02,02), (2C,03).
4. On fresh machines: `10 07 30 05 10 00 50 FF` outputs `07`, because it rewrites itself. `10 FE 20 03 FF` gives A=01, C=1. `10 05 22 06 FF 00 06` gives A=FF, C=1. `99` is `bad opcode` at 00. `40 FF` with byte `10` at FF is `missing operand` at FF; with `13` there, INX runs and then `bad pc`. `40 00` reaches `step limit`.

## Hints

- Fetch all instruction bytes and check them before changing anything.

## Extra challenge

Write an assembler with labels for these mnemonics.
