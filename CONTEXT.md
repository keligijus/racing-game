# Vector Rally

A turn-based, solo time-trial racing game: each Step the player chooses where the car goes next within what the car can physically reach, and tries to finish the track in as few Steps as possible.

## Language

### Movement

**Step**:
One turn of the race: the player sets an Aim, presses Go, and the car moves in a straight line from its Position to the Aim.
_Avoid_: Turn, move, tick

**Position**:
Where the car is on the track, as a continuous point (there is no grid).
_Avoid_: Cell, square, grid point

**Velocity**:
The displacement the car made in its last Step (new Position − old Position). It carries over as momentum into the next Step.
_Avoid_: Speed (speed is only the magnitude of Velocity)

**Coast Point**:
Position + Velocity: where the car would land next Step if it neither accelerated, braked nor turned.

**Reach Area**:
Every point the car can get to in the next Step. It surrounds the Coast Point and extends forward by the car's acceleration, backward by its braking (never past a standstill), and sideways by its grip, which shrinks as speed rises. At a standstill it is a small disc, so the car can pull away in any direction; the car never reverses.
_Avoid_: Move options, candidates, the 9 points

**Aim**:
The point inside the Reach Area that the player has picked for the next Step, shown as an arrow from the car: green when the Step gains speed, red when it loses speed, neutral when speed roughly holds, and a warning look when the Step would Crash.
_Avoid_: Target, destination

**Go**:
The player's explicit command that commits the Aim and carries out the Step.
_Avoid_: Confirm, submit, next

**Car Profile**:
The named set of numbers that defines a car's abilities (acceleration, braking, and how grip falls with speed) and so the shape of its Reach Area. The MVP has exactly one.
_Avoid_: Car stats, handling, physics config

### Track limits

**Crash**:
A Step whose straight-line path from Position to Aim leaves the track at any point. The car stops at the last on-track point along that path with Velocity zero; the Step still counts and there is no other penalty.
_Avoid_: Off-track, collision, spin-out

### Track layout

**Centreline**:
The smooth curve down the middle of the road, passing through every Control Point in order. Its direction defines "forward" for the Start Line, Checkpoints and Finish Line, and the track boundaries are derived from it and the Road Width.
_Avoid_: Racing line, spine, path

**Control Point**:
One authored point on the Centreline, with a position and a Road Width. A track is defined by its ordered list of Control Points; the first is the Start Line and the last is the Finish Line of a Stage, and a Control Point may be flagged as a Checkpoint.
_Avoid_: Node, vertex, waypoint

**Road Width**:
The full width of the road at a Control Point, varying linearly between Control Points. The track edges sit half a Road Width either side of the Centreline.
_Avoid_: Track width, lane width

**Stage**:
A point-to-point track: a single road from a Start Line to a Finish Line, with no laps. All MVP tracks are Stages.
_Avoid_: Level, map, course

**Circuit**:
A track whose Start Line and Finish Line coincide, run over one or more laps. Supported by the rules but not built for the MVP.
_Avoid_: Loop, lap track

**Start Line**:
The line where every run begins: the car sits on it at a standstill, facing the start direction.

**Checkpoint**:
A line across the track that must be crossed, in order and in the forward direction, before the Finish Line counts. A Stage may have none.
_Avoid_: Gate, waypoint, sector

**Finish Line**:
The line that ends the run when the car's path crosses it in the forward direction after every Checkpoint has been crossed in order.

### Scoring

**Run Time**:
The score of a finished run: the number of whole Steps taken before the finishing Step, plus the fraction of the finishing Step's path travelled before it crossed the Finish Line. Shown to the player as a clock time (each Step is a fixed slice of race time); lower is better.
_Avoid_: Score, step count, lap time
