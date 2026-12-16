# BodyPosition

Applies a force to maintain a constant position.

Inherits: [BodyMover](BodyMover.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| D | float | read and write | The damping applied as the part approaches its target position. |  |
| MaxForce | Vector3 | read and write | The maximum force the mover may apply along each axis. |  |
| P | float | read and write | Determines how aggressive of a force is applied in reaching the goal position. |  |
| Position | Vector3 | read and write | Determines the goal position toward which force will be applied. |  |
| maxForce | Vector3 | read and write | Another name for `MaxForce`. | Deprecated: use MaxForce |
| position | Vector3 | read and write | Another name for `Position`. | Deprecated: use Position |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Vector3 GetLastForce()` | Returns the last force recorded by the mover. |  |
| `Vector3 lastForce()` | Another name for `GetLastForce`. | Deprecated: use GetLastForce |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event ReachedTarget()` | Fires when the part reaches its target position. |  |

Inherited members are listed on [BodyMover](BodyMover.md), [Instance](Instance.md).
