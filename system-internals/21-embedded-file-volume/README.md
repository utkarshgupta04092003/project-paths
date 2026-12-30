# 21. Embedded File Volume

Store tiny named files inside one local byte file.

**Time:** about 17–24 hours

Before you start, you should know binary I/O and serialization.

## What to build

- Use eight data blocks of four bytes each and a separate metadata area.
- Allocate lowest free blocks.
- Free blocks on delete.
- Reject a write without enough room before mutating metadata.

## Sample fixture

Write a=ABCDE, b=hi, delete a, write c=123456789. Block IDs start at 0; file names are short ASCII and unique.

## Build and check

1. Write a to blocks 0,1 and b to block 2. Read both values exactly.
2. Delete a and see blocks 0,1 free while b stays readable.
3. Write c to blocks 0,1,3 and reload the image; c and b read with exact lengths.
4. Try writing 20 bytes to d when only four blocks remain and check no file or allocation changed.

## Hints

- Serialize file length independently from allocated block count.

## Extra challenge

Add a check for metadata pointing to overlapping blocks.
