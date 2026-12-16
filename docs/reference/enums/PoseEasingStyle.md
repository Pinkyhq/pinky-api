# PoseEasingStyle

The curve used to blend poses between keyframes.

| Item | Value | Description |
| --- | --- | --- |
| Linear | 0 | Poses interpolate linearly between keyframes. |
| Constant | 1 | Poses do not interpolate but snap to the keyframe indicated by the `PoseEasingDirection`. |
| Elastic | 2 | Pose interpolation overshoots like an elastic curve. |
| Cubic | 3 | Interpolates poses along a cubic curve. |
| Bounce | 4 | Pose interpolation produces a bounce-like effect between keyframes. |
