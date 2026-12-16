# RollOffMode

Describes how the volume of a positional sound falls with distance.

| Item | Value | Description |
| --- | --- | --- |
| Inverse | 0 | Volume decreases with the inverse of distance and levels off at the maximum distance. |
| Linear | 1 | Volume falls linearly to zero at the maximum distance. |
| LinearSquare | 2 | Volume follows the square of the linear falloff. |
| InverseTapered | 3 | Uses the quieter of the inverse and squared linear curves. |
