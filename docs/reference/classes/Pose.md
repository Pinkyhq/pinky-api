# Pose

Holds the `CFrame` applied to the `Motor6D` connected to its associated `BasePart`.

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| CFrame | CoordinateFrame | read and write | This `CFrame` applies to the `Motor6D` corresponding with the `Pose` when the `Motor6D.Transform` is changed. |  |
| EasingDirection | PoseEasingDirection | read and write | Specifies which end of the transition the easing curve affects. |  |
| EasingStyle | PoseEasingStyle | read and write | The curve used to interpolate between poses. |  |
| MaskWeight | float | read and write | Stores a mask weight that is omitted when the animation is compiled. |  |
| Weight | float | read and write | How strongly this pose contributes to the motion of the joint. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void AddSubPose(Instance pose)` | Adds a sub `Pose` to the `Pose` by parenting it. |  |
| `Objects GetSubPoses()` | Returns an array containing all sub `Pose` that have been added to a `Pose`. |  |
| `void RemoveSubPose(Instance pose)` | Removes a sub `Pose` from the `Pose` by parenting it to `nil`. |  |

Inherited members are listed on [Instance](Instance.md).
