# TweenBase

Abstract base class for in-between interpolation handlers.

Inherits: [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| PlaybackState | PlaybackState | read only | Read-only property that shows the current state for the `Tween` animation. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void Cancel()` | Halts playback and resets the tween variables. |  |
| `void Pause()` | Halts playback of the tween. |  |
| `void Play()` | Starts playback of a tween. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event Completed(PlaybackState playbackState)` | Fires when the tween finishes playing or when stopped with `TweenBase.Cancel`. |  |

Inherited members are listed on [Instance](Instance.md).
