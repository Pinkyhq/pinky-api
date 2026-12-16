# RocketPropulsion

Applies a force so that an assembly follows and faces a target part.

Inherits: [BodyMover](BodyMover.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| CartoonFactor | float | read and write | Determines the tendency of the assembly to face the `RocketPropulsion.Target`. |  |
| MaxSpeed | float | read and write | Determines the maximum speed at which the assembly will move toward the `RocketPropulsion.Target`. |  |
| MaxThrust | float | read and write | Determines the maximum amount of thrust that will be exerted to move the assembly. |  |
| MaxTorque | Vector3 | read and write | Determines the maximum amount of torque that may be exerted to rotate the assembly toward the `RocketPropulsion.Target`. |  |
| Target | Object | read and write | Determines the object toward which the assembly should follow/face. |  |
| TargetOffset | Vector3 | read and write | Determines the world offset from the `RocketPropulsion.Target` toward which the force/torque is exerted. |  |
| TargetRadius | float | read and write | Determines the maximum distance from the `RocketPropulsion.Target` at which the assembly must be in order for `RocketPropulsion.ReachedTarget` to be fired. |  |
| ThrustD | float | read and write | Determines the dampening applied to the assembly in order to prevent it from overshooting the `RocketPropulsion.Target`. |  |
| ThrustP | float | read and write | Determines how aggressive of a force is applied in reaching the `RocketPropulsion.Target`. |  |
| TurnD | float | read and write | Determines the amount of dampening that to use in reaching the `RocketPropulsion.Target`. |  |
| TurnP | float | read and write | Determines how aggressive of a torque is applied in facing the `RocketPropulsion.Target`. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void Abort()` | Causes the assembly to stop moving toward its `RocketPropulsion.Target`. |  |
| `void Fire()` | Causes the assembly to start moving toward its `RocketPropulsion.Target`. |  |
| `void fire()` | Another name for `Fire`. | Deprecated: use Fire |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event ReachedTarget()` | Fires when the assembly comes within `RocketPropulsion.TargetRadius` of the `RocketPropulsion.Target`. |  |

Inherited members are listed on [BodyMover](BodyMover.md), [Instance](Instance.md).
