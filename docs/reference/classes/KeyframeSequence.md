# KeyframeSequence

This object stores all of the `Keyframe` and other data for the animation.

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Loop | bool | read and write | Whether playback repeats when it reaches the end of the sequence. |  |
| Priority | AnimationPriority | read and write | The priority used when blending this sequence with other animations. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void AddKeyframe(Instance keyframe)` | Adds a `Keyframe` to the `KeyframeSequence` by parenting it to the `KeyframeSequence`. |  |
| `Objects GetKeyframes()` | Returns all direct children. Use `child:IsA("Keyframe")` to pick out the keyframes. |  |
| `void RemoveKeyframe(Instance keyframe)` | This method removes a `Keyframe` from the `KeyframeSequence` by setting its parent to `nil`. |  |

Inherited members are listed on [Instance](Instance.md).
