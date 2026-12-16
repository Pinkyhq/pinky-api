# HumanoidStateType

The movement and physics states of a `Humanoid`.

| Item | Value | Description |
| --- | --- | --- |
| FallingDown | 0 | The character has lost its balance. |
| Ragdoll | 1 | The character is falling without control of its limbs. |
| GettingUp | 2 | The character is recovering its balance. |
| Jumping | 3 | The character is starting a jump. |
| Swimming | 4 | The character is swimming in water. |
| Freefall | 5 | The character is in the air after a jump or fall. |
| Flying | 6 | The character is flying. |
| Landed | 7 | The character has just touched down after a fall. |
| Running | 8 | The character is standing or moving on the ground. |
| RunningNoPhysics | 10 | Ground movement without full physics simulation. |
| StrafingNoPhysics | 11 | Sideways movement without full physics simulation. |
| Climbing | 12 | The character is climbing a surface. |
| Seated | 13 | The character is sitting on a seat. |
| PlatformStanding | 14 | The character is standing on a platform without controlling movement. |
| Dead | 15 | The character has died. |
| Physics | 16 | The character supplies no movement forces of its own. |
| None | 18 | Marks the absence of a movement state. |
