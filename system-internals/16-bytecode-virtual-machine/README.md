# 16. Bytecode Virtual Machine

Compile tiny arithmetic functions to instructions and run them on a stack VM.

**Time:** about 14–20 hours

Before you start, you should know parsing and stacks, or start from your Tiny Calculator Language parser.

## What to build

- Support PUSH, ADD, LOAD_ARG, CALL, RET and HALT.
- CALL consumes its one argument and creates a frame.
- RET returns one value.
- Detect stack underflow and invalid instructions.

## Sample fixture

Main: PUSH 3; CALL twice; PUSH 4; ADD; HALT. twice: LOAD_ARG; LOAD_ARG; ADD; RET. Invalid program: ADD; HALT.

## Build and check

1. Check the function stack grows to [3,3] before ADD.
2. After RET confirm main stack [6] and one active frame.
3. HALT with main stack [10] and no extra frames.
4. Run invalid program and report underflow at instruction 0 without crashing the host process.

## Hints

- Store instruction pointer, stack base and argument separately per frame.

## Extra challenge

Add conditional branches and one recursive fixture.
