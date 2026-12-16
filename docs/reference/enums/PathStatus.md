# PathStatus

Describes the outcome of a path search.

| Item | Value | Description |
| --- | --- | --- |
| Success | 0 | Path found successfully. |
| ClosestNoPath | 1 | The path ends at the closest point found because the goal is unreachable. |
| ClosestOutOfRange | 2 | The path ends at the closest point reached within the distance limit. |
| FailStartNotEmpty | 3 | The start position is obstructed. |
| FailFinishNotEmpty | 4 | The destination is obstructed. |
