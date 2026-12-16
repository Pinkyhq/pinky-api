# BodyAngularVelocity

Applies a torque to maintain a constant angular velocity.

Inherits: [BodyMover](BodyMover.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AngularVelocity | Vector3 | read and write | Determines the axis of rotation (direction) and the rotational velocity (magnitude) in radians/s. |  |
| MaxTorque | Vector3 | read and write | Determines the limit of torque that may be exerted on each world axis. |  |
| P | float | read and write | Determines how aggressive of a torque is applied in reaching the goal angular velocity. |  |
| angularvelocity | Vector3 | read and write | Another name for `AngularVelocity`. | Deprecated: use AngularVelocity |
| maxTorque | Vector3 | read and write | Another name for `MaxTorque`. | Deprecated: use MaxTorque |

Inherited members are listed on [BodyMover](BodyMover.md), [Instance](Instance.md).
