# 16. Bytecode Virtual Machine

Build an assembler (text to bytes) and a virtual machine that runs those bytes. It helps you understand how languages like Java run code.

**Time:** about 16–22 hours

Before you start, you should know stacks, function calls and binary files.

## What to build

- File: bytes `56 4D`, function count (1 byte), then per function: argument count (1), code length (2), code. Function 0 is `main`, with 0 arguments. Numbers are big-endian (largest part first).
- Opcodes (hex): `01` PUSH (4-byte signed number), `02` ADD, `03` SUB, `04` MUL, `05` DIV, `06` LT (1 if less, else 0), `07` JMP, `08` JZ (pop; jump if 0), `09` LOAD_ARG (1-byte index), `0A` CALL (1-byte function), `0B` RET, `0C` HALT, `0D` PRINT (pop and print). Jump targets are 2-byte offsets within the function.
- Two-value operations pop b, then a, and push a op b. Results wrap to signed 32 bits. DIV rounds toward zero.
- CALL pops the arguments (first pushed is argument 0) into a new frame. A frame cannot pop its caller's values. RET returns the top value and discards the frame.
- Traps print `trap NAME fn=F pc=P` (function, offset): `underflow`, `divide by zero`, `ret from main`, `bad pc` (past the end), `stack overflow` (over 100 frames or 1000 values), `step limit` (after 100000 instructions).
- Before running, print `load error` for wrong magic, wrong lengths, unknown opcode, jump not to an instruction start, or bad function or argument number.

## Sample program

```text
func main 0
  PUSH 3
  CALL twice
  PUSH 4
  ADD
  PRINT
  PUSH 5
  CALL fact
  PRINT
  HALT
func twice 1
  LOAD_ARG 0
  LOAD_ARG 0
  ADD
  RET
func fact 1
  LOAD_ARG 0
  PUSH 2
  LT
  JZ rec
  PUSH 1
  RET
rec:
  LOAD_ARG 0
  LOAD_ARG 0
  PUSH 1
  SUB
  CALL fact
  MUL
  RET
```

## Build and check

1. Assemble: 72 bytes, starting `56 4D 03 00 00 17 01 00 00 00 03 0A 01`. The last function starts `01 00 1F 09 00 01 00 00 00 02 06 08 00 11`.
2. Run: prints 10 and 120, halting after 63 instructions with at most 6 frames. A trace shows `fn=1 pc=4 ADD stack=[3,3]`.
3. In `main`: `ADD, HALT` traps underflow at pc 0. `PUSH 1, PUSH 0, DIV` traps at pc 10. Printed results: 2147483647+1 is -2147483648; 65536×65536 is 0; -7÷2 is -3; -2147483648÷-1 is -2147483648. With `PUSH 9, PUSH 1, CALL f, HALT` and `f` (1 argument) being `ADD, RET`: underflow `fn=1 pc=0`.
4. A function calling itself forever (`LOAD_ARG 0, CALL loop, RET`, started by `PUSH 1, CALL loop, HALT`) traps `stack overflow fn=1 pc=2`. `top: JMP top` traps `step limit fn=0 pc=0`. In the 72-byte file, removing the last byte, changing the first `06` in `fact` to `FF`, or changing `08 00 11` to `08 00 12` each gives `load error`.

## Hints

- Assemble in two passes: find label offsets, then write bytes.

## Extra challenge

Write a disassembler and check that reassembly gives identical bytes.
