# 20. Stateful Property Test Lab

Test a bounded queue with a simple reference model.

**Time:** about 14–20 hours

Before you start, you should know data structures and generated test inputs.

## What to build

- Generate push/pop action sequences with a seed.
- Compare results and contents after each action.
- Capture the failing seed and sequence.
- Shrink by removing operations while preserving the failure.

## Sample fixture

Queue capacity two. Bug fixture deletes the newest item when a third push arrives and leaves the new item; correct behavior rejects overflow. Fixed sequence push A,pop,push B,push C,push D,pop.

## Build and check

1. Run the fixed sequence and find first mismatch at push D with correct contents [B,C].
2. Shrink it by deleting irrelevant actions to push B,push C,push D and confirm the same overflow error.
3. Run generated sequences twice with the same seed and count and compare them in order.
4. Fix overflow and check reference and target match for the original and shrunk fixtures.

## Hints

- Check return values as well as stored queue state.

## Extra challenge

Add another shrink strategy that simplifies data values.
