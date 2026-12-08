# Continuous reach-area movement instead of grid vector rally

Classic vector rally moves the car on a grid, picking one of 9 points around Position + Velocity. We dropped the grid: positions and velocities are continuous, and each Step the player taps any point in a **Reach Area**. That area is built around the Coast Point (Position + Velocity) and stretches forward by the car's acceleration, backward by its braking (only down to a stop), and sideways by grip that shrinks with speed. We chose this because the 9-point grid felt too restrictive and handled every speed the same. The speed-dependent shape makes "brake before the corner, power out of it" the core skill, and a pure engine can still compute it exactly from a small Car Profile.

## Consequences

- Track boundaries, crash detection and line crossings are continuous geometry (path-against-boundary intersection), not cell lookups.
- Input is "tap a point in an area", not "pick 1 of 9 targets".
- The engine works on floating-point numbers, so staying deterministic (for replays and ghosts) needs deliberate care.
- Despite the name, this is not grid vector rally; don't "restore" the grid.
