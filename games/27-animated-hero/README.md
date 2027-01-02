# 27. Animated Hero

Build a training yard where your own hero walks, swings at a straw dummy and gets knocked back. It shows game makers how pictures, timing and hit rules stay in step.

**Time:** about 10–15 hours

Before you start, you should know a fixed-step game loop, keyboard input and how to draw shapes or pictures in sequence.

## What to build

- Each tick (one step of game time), the hero is in one **state**. Its local tick counts from 1. The picture number is local tick ÷ 2, rounded up. Draw your own pictures.

| State | Length | Active local ticks | Damage |
| :--- | ---: | ---: | ---: |
| Idle (loops) | 4 | none | 0 |
| Run (loops) | 6 | none | 0 |
| Swing | 6 | 3–4 | 1 |
| Big swing | 8 | 4–6 | 2 |
| Hurt | 4 | none | 0 |

- Process each tick in this order. First advance: raise the local tick, loop, or leave a finished state. Then apply input. Then apply active damage.
- A finished Swing starts Big swing if one is queued; otherwise attacks and Hurt end in Idle, or Run if move is held.
- A hazard (H) starts Hurt, removes 1 of 3 health and clears the queue. It is ignored during Hurt and the 3 ticks after it.
- Attack (A) starts Swing from Idle or Run. During Swing local ticks 4–6 it queues Big swing. Otherwise it is ignored.
- Idle becomes Run while move (M) is held, and back.
- One swing damages the dummy at most once. The dummy has 5 health and is always in reach.
- At 0 health the hero is Down and ignores input until Restart.

## Sample script

The hero starts so that tick 1 is Idle, local 1. M is held on ticks 3–5.

```text
A: 7, 10, 21, 24, 31
H: 23, 28, 30, 37
```

## Build and check

Print `tick state local picture` for each tick.

1. Ticks 3–5 are Run 1–3. Tick 6 is Idle 1. Tick 7 is Swing 1. At tick 9 (picture 2) the dummy falls to 4.
2. Tick 13 starts Big swing. At tick 16 the dummy falls to 2. Ticks 17 and 18 do no more damage.
3. Tick 21 starts Swing. Tick 23 is Hurt 1: the swing never hits. The attack at 24 is ignored.
4. Tick 27 is Idle 1, and H at 28 is ignored. H at 30 leaves 1 health. H at 37 puts the hero Down. Restart, attack only on ticks 7 and 8: there is no Big swing.

## Hints

- Keep states in a data table, not in drawing code.
- Record which targets the current swing has already hit.

## Extra challenge

Add a debug view that shows the hit area and lets you pause and step one tick.
