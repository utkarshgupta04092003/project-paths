# 11. CSV Pipeline Toolkit

Build filter and select commands that compose in a shell pipeline.

**Time:** about 5–8 hours

Before you start, you should know CSV and basic commands.

## What to build

- Read standard input or a filename.
- Preserve quoted commas.
- Send data only to standard output and diagnostics to standard error.
- Return status 2 for unknown columns.

## Sample fixture

CSV rows (id,name,team): 1,"Lee, Sam",art; 2,Mira,lab; 3,Jo,art. Include the header.

## Build and check

1. Filter team=art and see rows 1 and 3 with their original column order.
2. Pipe into select name,id and see header name,id then "Lee, Sam",1 and Jo,3.
3. Filter team=music: write the header and return status 0.
4. Select missing column state: return status 2 and print no CSV.

## Hints

- Use the standard CSV parser and writer in your language.

## Extra challenge

Handle a quoted field spanning multiple lines.
