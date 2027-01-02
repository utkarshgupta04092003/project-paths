# 30. Portable Archive Packer

Build a tool that packs a folder into a `.tar` archive (many files in one) and unpacks it safely. Your archives will work with the `tar` command on Windows, macOS and Linux.

**Time:** about 10–14 hours

Before you start, you should know binary files, byte positions, and octal (base 8) numbers. Write the format yourself, without an archive library.

## What to build

- `pack OUT FOLDER`, `list ARCHIVE` (prints `SIZE PATH`) and `extract ARCHIVE DEST`.
- Use the `ustar` format: a 512-byte header per entry, then data padded with zeros to 512. Write two zero blocks at the end. A reader stops at the first; none means `truncated archive`.
- Header fields (offset, length): name 0,100; mode 100,8; user 108,8; group 116,8; size 124,12; time 136,12; checksum 148,8; type 156,1 (`0` file, `5` folder); `ustar` plus zero byte 257,6; `00` 263,2; prefix 345,155. Numbers are zero-padded octal ending in a zero byte; when reading, also accept a space before or instead of it. Leave all other header bytes zero.
- Checksum: add all header bytes, counting its own field as spaces. Write six octal digits, a zero byte and a space.
- For repeatable output: sort entries by path bytes, use mode 644 (folders 755), and zero for user, group and time. Folder names end in `/`. Skip links.
- A path over 100 bytes is split at a `/` into prefix and name; if impossible, say `path too long`.
- Before writing anything, check the whole archive. Refuse `unsafe path` (starts with `/`, has a `..` part, `\` or `:`), `bad checksum`, `truncated archive`, `unsupported entry` (other types) and `duplicate path`. Never overwrite a file.
- Exit with 0 on success, 1 for refusal, 2 for usage.

## Sample folder

Create `in/` with a script. The long names are 60 letters `d` and 60 letters `f`.

| Path | Contents |
| :--- | ---: |
| `a.txt` | `hello` plus LF (6 bytes) |
| `b.bin` | bytes `00`–`FF`, twice (512) |
| `docs/over.bin` | 513 letters `x` |
| `docs/zero.txt` | empty |
| `empty/` | empty folder |
| `ddd…d/fff…f` | `long` plus LF (5) |

## Build and check

1. `pack out.tar in` makes exactly 7680 bytes with 8 entries, in this order: `a.txt`, `b.bin`, the `d` folder, its file, `docs/`, `over.bin`, `zero.txt`, `empty/`. The size field of `over.bin` reads `00000001001`.
2. `tar -tf out.tar` lists the 8 entries, and `tar -xf` into a new folder restores the same bytes. Change only file times and pack again: identical archive.
3. Extract with your tool: all files and folders match, including the empty one. Extracting there again is refused. Then make an archive with the system tool, naming the five top items: `tar --format=ustar -cf other.tar -C in a.txt b.bin docs empty ddd…d` (on macOS, first set `COPYFILE_DISABLE=1`). Your tool lists and extracts it.
4. Each bad copy is refused and creates nothing: cut to 5000 or 6656 bytes; change byte 0 only; rename `a.txt` to `../x.txt` and fix the checksum; set its type to `2` and fix the checksum.

## Hints

- Write one function that builds a header, and test it alone.
- Check every entry first, then extract in a second pass.

## Extra challenge

Compress the archive with gzip using a library.
