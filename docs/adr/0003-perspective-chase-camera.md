# The locked camera is a tilted perspective chase, heading-up

The game uses one locked camera: a perspective camera (vertical field of view 50°) tilted 50° down from the horizontal, that follows the car with the car's heading pointing up the screen. It is framed so that the car sits 78% of the way down the stage and the top edge reaches the far end of the Reach Area plus 10 m. It follows with a 0.35 s lag, and pinch zoom scales that framing. We chose it over top-down (heading-up or north-up) and orthographic isometric (fixed 45° or road-up chase) after driving all five on a phone in portrait (prototype `prototypes/camera/`, issue #5). It was the clear pick on the phone. Its Reach Area stayed readable and easy to hit even when long and narrow at speed. Perspective also shows the road ahead shrinking into the distance, which gives it the most 3D feel of the five while keeping the forward view heading-up.

## Consequences

- Screen and world are not linearly related: a touch maps to the track by raycasting onto the ground plane, and the fine-drag gain applies to the ground-plane movement, so it is stronger toward the far end of the view.
- The Reach Area, track and Checkpoints are drawn on the ground and foreshorten. The Aim arrow, coast projection and labels are drawn at a fixed pixel width so they stay crisp. Foreshortening of the far Reach Area at speed was judged acceptable.
- Framing is solved from the car's speed and the Reach Area every Step, not fixed: the camera height and distance behind the car change with speed (and with pinch zoom).
- Tall scenery near the road can hide parts of the Reach Area; track dressing has to respect that.
- The camera is presentation only: it never feeds the deterministic engine.
