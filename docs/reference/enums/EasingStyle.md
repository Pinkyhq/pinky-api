# EasingStyle

Enum used with `TweenInfo` to control the motion of a `Tween`.

| Item | Value | Description |
| --- | --- | --- |
| Linear | 0 | Moves at a constant speed. |
| Sine | 1 | Speed is determined by a sine wave for a gentle easing motion. |
| Back | 2 | Slightly overshoots the target, then backs into place. |
| Quad | 3 | Similar to `Sine` but with a slightly sharper curve based on quadratic interpolation. |
| Quart | 4 | Uses a fourth-degree curve. |
| Quint | 5 | Uses a fifth-degree curve. |
| Bounce | 6 | Bounces back from the target several times before settling. |
| Elastic | 7 | Moves as if attached to a rubber band, overshooting the target several times. |
