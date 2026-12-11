# AnimationTrack

Inherits: [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| Animation | Object | read only |  |
| IsPlaying | bool | read only |  |
| Length | float | read only |  |
| Looped | bool | read and write |  |
| Priority | AnimationPriority | read and write |  |
| Speed | float | read only |  |
| TimePosition | float | read and write |  |
| WeightCurrent | float | read only |  |
| WeightTarget | float | read only |  |

## Functions

| Signature | Notes |
| --- | --- |
| `void AdjustSpeed(float speed)` |  |
| `void AdjustWeight(float weight, float fadeTime)` |  |
| `double GetTimeOfKeyframe(string keyframeName)` |  |
| `void Play(float fadeTime, float weight, float speed)` |  |
| `void Stop(float fadeTime)` |  |

## Events

| Signature | Notes |
| --- | --- |
| `event DidLoop()` |  |
| `event KeyframeReached(string keyframeName)` |  |
| `event Stopped()` |  |

Inherited members are listed on [Instance](Instance.md).
