# Keyframe

A `Keyframe` holds the `Pose` applied to joints in a `Model` at a given point of time in an animation.

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Time | float | read and write | The `Keyframe` time position (in seconds) in an animation. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void AddPose(Instance pose)` | Adds a `Pose` to the `Keyframe` by parenting it to the keyframe. |  |
| `Objects GetPoses()` | Returns all direct children. Use `child:IsA("Pose")` to pick out the poses. |  |
| `void RemovePose(Instance pose)` | Removes a `Pose` from the `Keyframe` by setting its `Instance.Parent` to `nil`. |  |

Inherited members are listed on [Instance](Instance.md).
