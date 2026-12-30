# 11. Packed Bit Vector

Store yes/no values densely while fixing a portable byte layout.

**Time:** about 6–9 hours

Before you start, you should know integer bit operations.

## What to build

- Store index 0 in the low bit of byte 0.
- Enforce logical length even when bytes have spare bits.
- Clear padding on serialization.
- Support set, clear and count.

## Sample fixture

Use logical length 10, initially all clear. Set indices 0,3,8,9 in that order. Use hexadecimal byte notation.

## Build and check

1. Read and count the set indices: 0,3,8,9 with count 4.
2. Serialize the data bytes as 09 03.
3. Clear index 3: bytes become 01 03 and count 3.
4. Reject index 10. Load 01 FF under length 10 with the rule that padding is cleared: reserialization is 01 03.

## Hints

- Test first and last bits of each byte.

## Extra challenge

Implement rank queries counting set values up through an index.
