# Tracks are stored as centreline source; boundaries are derived

A track file stores only authoring intent: an ordered list of Control Points (`x`, `y`, Road Width, optional `checkpoint` flag) in flat 2D metres. The engine compiles that into left and right boundary polylines at load time, using centripetal Catmull-Rom for the Centreline and linear interpolation for the width. The Start Line, Checkpoints and Finish Line are also derived: each spans the full road, perpendicular to the Centreline at its Control Point. We chose this over storing boundary polygons because a future track editor can then edit exactly what's on disk, so round-trips are lossless by construction. A track is also small enough that an agent can hand-author one in a self-contained ticket, and a whole class of bugs disappears: lines that miss an edge, Checkpoints facing backwards, edges that drift apart.

## Consequences

- The curve type and compile step are part of the format: changing them reshapes every existing track, so that takes a `formatVersion` bump.
- To stay deterministic, the compiler uses only `+ − × ÷ sqrt` at fixed sampling. It does not repair geometry: folded bends and self-intersections are validation errors the author fixes.
- Checkpoints can only sit on Control Points; to put one mid-straight, add a point there.
- Features the Centreline can't express (islands, forks, square corners) need a future format version with new optional fields.
