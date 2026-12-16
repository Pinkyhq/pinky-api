# UserInputState

Indicates the stage of an input action.

| Item | Value | Description |
| --- | --- | --- |
| Begin | 0 | Occurs when an `InputObject` starts to interact with the game. |
| Change | 1 | Occurs each frame an `InputObject` has already begun interacting with the game and part of its state is changing. |
| End | 2 | Occurs when an `InputObject` finishes interacting with the game. |
| Cancel | 3 | The action was interrupted. |
| None | 4 | No input state applies. |
