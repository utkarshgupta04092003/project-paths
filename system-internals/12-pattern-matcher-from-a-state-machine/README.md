# 12. Pattern Matcher from a State Machine

Build a small pattern engine covering literals, dot, and repetition for original input strings.

**Time:** about 10–15 hours

Before you start, you should know state graphs.

## What to build

- Match the whole string.
- Dot matches one visible ASCII character.
- Star repeats its preceding atom zero or more times.
- Reject star without a preceding atom or repeated star.
- Escape syntax can be left out of scope.

## Sample fixture

Patterns ab*c, a.c and a*; strings ac, abc, abbbc, abbd, empty. For a.c also test axc.

## Build and check

1. For ab*c accept ac, abc and abbbc, reject abbd.
2. For a.c accept axc and abc, reject ac and abbbc.
3. For a* accept empty and aaa, reject ab.
4. Reject *a and a** as invalid patterns.

## Hints

- Represent candidate states as a set, including transitions that consume no input.

## Extra challenge

Add grouping and alternatives using additional graph transitions.
