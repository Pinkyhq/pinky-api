# SurfaceType

Used to determine how a surface should be displayed on a part and how automatic surface joints should behave.

| Item | Value | Description |
| --- | --- | --- |
| Smooth | 0 | Adds no details on the surface. |
| Glue | 1 | Adds an "X" pattern across the surface. |
| Weld | 2 | Adds an "X" pattern across the surface. |
| Studs | 3 | Adds square studs across the surface. |
| Inlet | 4 | Adds square holes across the surface where studs would be. |
| Universal | 5 | Adds a checker pattern to the surface using studs and inlets. |
| Hinge | 6 | Adds a yellow hinge to the surface. |
| Motor | 7 | A motor that drives rotation at a target velocity. |
| SteppingMotor | 8 | A motor that drives rotation toward an angle. |
| Unjoinable | 9 | Initiates no joint of its own but can accept a joint from the opposite face. |
| SmoothNoOutlines | 10 | A smooth face without outlines. |
