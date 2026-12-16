# CameraType

Describes the camera behavior mode if using the default `PlayerScripts`.

| Item | Value | Description |
| --- | --- | --- |
| Fixed | 0 | Camera is stationary. |
| Attach | 1 | Camera moves with the subject at a fixed offset and will rotate as the subject rotates. |
| Watch | 2 | Camera is stationary but will rotate to keep the subject in the center of the screen. |
| Track | 3 | Camera moves with the subject but does not rotate automatically. |
| Follow | 4 | Camera moves with the subject and rotates to keep the subject in the center. |
| Custom | 5 | Lets the default camera scripts control the view. |
| Scriptable | 6 | Leaves camera movement entirely to scripts. |
| Orbital | 7 | The camera has a fixed Y position, but can be rotated around the player. |
