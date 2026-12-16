# BodyGyro

Applies a torque to maintain a constant orientation.

Inherits: [BodyMover](BodyMover.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| CFrame | CoordinateFrame | read and write | Determines the target orientation (translational component ignored). |  |
| D | float | read and write | Determines the amount of dampening to use in reaching the goal `BodyGyro.CFrame`. |  |
| MaxTorque | Vector3 | read and write | Determines the limit on how much torque that may be applied to each axis. |  |
| P | float | read and write | Determines how aggressive of a torque is applied in reaching the goal orientation. |  |
| cframe | CoordinateFrame | read and write | Another name for `CFrame`. | Deprecated: use CFrame |
| maxTorque | Vector3 | read and write | Another name for `MaxTorque`. | Deprecated: use MaxTorque |

Inherited members are listed on [BodyMover](BodyMover.md), [Instance](Instance.md).
