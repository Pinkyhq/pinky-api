# EnviromentalPhysicsThrottle

Controls how often environmental physics runs.

| Item | Value | Description |
| --- | --- | --- |
| DefaultAuto | 0 | Automatically adjusts throttle level based on performance. |
| Disabled | 1 | Runs every physics step. |
| Always | 2 | Applies maximum throttling. |
| Skip2 | 3 | Runs 1 out of every 2 steps (50% reduction). |
| Skip4 | 4 | Runs 1 out of every 4 steps (75% reduction). |
| Skip8 | 5 | Runs 1 out of every 8 steps (87.5% reduction). |
| Skip16 | 6 | Runs 1 out of every 16 steps (93.75% reduction). |
