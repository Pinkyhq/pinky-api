# RuntimeUndoBehavior

Determines how changes made during a play test are grouped for undo.

| Item | Value | Description |
| --- | --- | --- |
| Aggregate | 0 | Groups changes made during a run into one undo step. |
| Snapshot | 1 | Records positions and velocities at each undo point. |
| Hybrid | 2 | Records edit operations while excluding incidental physics movement. |
