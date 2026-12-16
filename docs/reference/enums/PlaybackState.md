# PlaybackState

Describes the current state of a `Tween` in its `Tween.PlaybackState` property.

| Item | Value | Description |
| --- | --- | --- |
| Begin | 0 | The tween has been created, but has yet to be played. |
| Delayed | 1 | The tween is waiting for the duration specified in its `TweenInfo.DelayTime`. |
| Playing | 2 | The tween is in progress. |
| Paused | 3 | The tween is paused in the middle of playing. |
| Completed | 4 | The tween completed successfully. |
| Cancelled | 5 | The tween was canceled before completion. |
