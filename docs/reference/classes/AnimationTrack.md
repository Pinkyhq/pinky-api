# AnimationTrack

Controls the playback of an animation on an `Animator`.

Inherits: [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Animation | Object | read only | The `Animation` object that was used to create this `AnimationTrack`. |  |
| IsPlaying | bool | read only | A read-only property that returns true when the `AnimationTrack` is playing. |  |
| Length | float | read only | A read-only property that returns the length (in seconds) of an `AnimationTrack`. |  |
| Looped | bool | read and write | Sets whether the animation will repeat after finishing. |  |
| Priority | AnimationPriority | read and write | Sets the priority of an `AnimationTrack`. |  |
| Speed | float | read only | Read-only property that gives the current playback speed of the `AnimationTrack`. |  |
| TimePosition | float | read and write | The playback position in seconds. |  |
| WeightCurrent | float | read only | The track's contribution to the animation at this point in the fade. |  |
| WeightTarget | float | read only | The weight the track is approaching as it fades. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void AdjustSpeed(float speed)` | Changes the `AnimationTrack.Speed` of an animation. |  |
| `void AdjustWeight(float weight, float fadeTime)` | Changes the track's weight over the given fade time. |  |
| `double GetTimeOfKeyframe(string keyframeName)` | Returns the time position of the first `Keyframe` of the given name in an `AnimationTrack`. |  |
| `void Play(float fadeTime, float weight, float speed)` | Starts playback with the supplied fade time, weight, and speed. |  |
| `void Stop(float fadeTime)` | Fades the track out over the supplied time. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event DidLoop()` | Fires when the animation repeats. |  |
| `event KeyframeReached(string keyframeName)` | Fires when playback reaches a named keyframe. |  |
| `event Stopped()` | Fires when the `AnimationTrack` finishes playing. |  |

Inherited members are listed on [Instance](Instance.md).
