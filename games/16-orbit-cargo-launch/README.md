# 16. Orbit Cargo Launch

Build a skill game that launches a parcel toward a marked receiving ring.

**Time:** about 11–16 hours

Before you start, you should know velocity, position and simple geometry.

## What to build

- Advance physics in fixed steps separate from display frames.
- Use semi-implicit Euler by updating velocity first.
- Detect passage across the target x by linear interpolation.
- Check target height before ending the throw.

## Sample fixture

Start position (0,0), velocity (2,4), gravity (0,-2) per second, timestep 1 second. Target center (5,1), vertical tolerance .2.

## Build and check

1. After one step report position (2,2) and velocity (2,2).
2. After two steps report (4,2), velocity (2,0).
3. After step three report (6,0) and interpolate y=1 at x=5, scoring a hit.
4. Repeat with target center (5,1.4); mark miss. Repeat first target at a different display rate and preserve the hit.

## Hints

- Keep the previous and current simulation positions.

## Extra challenge

Add wind with a repeatable per-step schedule.
