# 17. Encrypted Local Notes

Store fictional notes using a vetted authenticated-encryption library and an isolated test key store.

**Time:** about 11–15 hours

Before you start, you should know file I/O and basic key management.

## What to build

- Use library defaults for nonce generation or the library's documented wrapper.
- Store ciphertext and needed metadata only.
- Separate key material from notes.
- Fail generically if the library rejects an invalid sealed record.

## Sample fixture

Notes A=paper boat and B=river stone. Use a temporary library-backed key store and a disposable test directory. Keep a malformed placeholder record solely for the failure check.

## Build and check

1. Save A and B, restart and read both with their original text.
2. Save identical text as a new note and verify it gets a distinct sealed record per library-generated metadata.
3. Save identical text as a new note. Check that the library can independently open both records and that this library-generated fixture produced distinct sealed records.
4. Open the malformed placeholder: fail with a generic error and still read A normally.

## Hints

- Keep file writes atomic and rely on the library for encryption and record validation.

## Extra challenge

Add key rotation through the library while preserving readable old records.
