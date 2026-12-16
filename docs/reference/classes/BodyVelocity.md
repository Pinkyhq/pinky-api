# BodyVelocity

Applies a force to maintain a constant velocity.

Inherits: [BodyMover](BodyMover.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| MaxForce | Vector3 | read and write | The maximum force the mover may apply along each axis. |  |
| P | float | read and write | Determines how aggressive of a force is applied in reaching the goal velocity. |  |
| Velocity | Vector3 | read and write | Determines the goal velocity. |  |
| maxForce | Vector3 | read and write | Another name for `MaxForce`. | Deprecated: use MaxForce |
| velocity | Vector3 | read and write | Another name for `Velocity`. | Deprecated: use Velocity |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Vector3 GetLastForce()` | Returns the last force recorded by the mover. |  |
| `Vector3 lastForce()` | Another name for `GetLastForce`. |  |

Inherited members are listed on [BodyMover](BodyMover.md), [Instance](Instance.md).
