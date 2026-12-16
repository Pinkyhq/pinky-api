# TweenInfo

Stores parameters for `Tween`.

## Constructors

| Signature | Description | Notes |
| --- | --- | --- |
| `TweenInfo TweenInfo.new(float time = 1.0, Enum.EasingStyle easingStyle = Enum.EasingStyle.Quad, Enum.EasingDirection easingDirection = Enum.EasingDirection.Out, int repeatCount = 0, bool reverses = false, float delayTime = 0)` | Creates a `TweenInfo` from the provided parameters. |  |

## Properties

| Signature | Description | Notes |
| --- | --- | --- |
| `float TweenInfo.Time` | Duration of the tween, in seconds. |  |
| `float TweenInfo.DelayTime` | Time of delay until the tween begins, in seconds. |  |
| `int TweenInfo.RepeatCount` | Number of times the tween repeats. |  |
| `bool TweenInfo.Reverses` | Whether the tween plays backward after reaching its goal. |  |
| `Enum.EasingStyle TweenInfo.EasingStyle` | The style in which the tween executes. |  |
| `Enum.EasingDirection TweenInfo.EasingDirection` | The direction in which the tween executes. |  |

## Operators

- `==`
