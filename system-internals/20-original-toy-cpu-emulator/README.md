# 20. Original Toy CPU Emulator

Emulate a small original CPU with one register and byte memory.

**Time:** about 16–23 hours

Before you start, you should know hexadecimal bytes and integer wrapping.

## What to build

- Use register A, program counter PC and 16 bytes of memory.
- Implement opcode 10 load immediate, 20 add immediate modulo 256, 30 store A to operand address, FF halt.
- Reject instructions with missing or invalid operands.

## Sample fixture

Program starts at address 0 with hex bytes 10 FE 20 03 30 0F FF and zero-filled remainder. Increment PC as each byte is fetched.

## Build and check

1. After load, A=FE and PC=2.
2. After add, A=01 and PC=4.
3. After store, memory at hex 0F is 01 and PC=6.
4. After halt, PC=7 and A=01; run a separate invalid store to address 10 hex and report invalid address.

## Hints

- Keep traces for both operand fetch and instruction completion.

## Extra challenge

Add a conditional branch and single-step breakpoint.
