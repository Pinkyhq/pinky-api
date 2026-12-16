# AnimationPriority

Determines how animations playing together contribute to a joint's motion.

| Item | Value | Description |
| --- | --- | --- |
| Idle | 0 | An idle pose takes priority over `Core`. |
| Movement | 1 | Movement takes priority over idle poses. |
| Action | 2 | Actions take priority over movement and idle poses. |
| Core | 1000 | The lowest priority, used for default animations. |
