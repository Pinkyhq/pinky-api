# SlidingBallConstraint

The base class for constraints that allow their attachments to slide along an axis.

Inherits: [Constraint](Constraint.md) › [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| ActuatorType | ActuatorType | read and write | Sets whether the translation of the `SlidingBallConstraint` is actuated and, if so, what kind of actuation. |  |
| CurrentPosition | float | read only | The current offset between the constraint's `Attachment`. |  |
| LimitsEnabled | bool | read and write | Sets whether the `SlidingBallConstraint` will limit the range of translation. |  |
| LowerLimit | float | read and write | The lower positional limit along the X axis of `Constraint.Attachment0` if `SlidingBallConstraint.LimitsEnabled` is true. |  |
| MotorMaxAcceleration | float | read and write | The maximum acceleration the motor can apply. |  |
| MotorMaxForce | float | read and write | The maximum force the motor can apply. |  |
| Restitution | float | read and write | Determines how strongly the joint bounces at the ends of its travel. |  |
| ServoMaxForce | float | read and write | The maximum force the servo can apply. |  |
| Size | float | read and write | The constraint's visualized size. |  |
| Speed | float | read and write | The speed at which the servo approaches its target position. |  |
| TargetPosition | float | read and write | The constraint's attempted target position when `SlidingBallConstraint.ActuatorType` is set to `ActuatorType`. |  |
| UpperLimit | float | read and write | The upper positional limit along the X axis of `Constraint.Attachment0` if `SlidingBallConstraint.LimitsEnabled` is true. |  |
| Velocity | float | read and write | The constraint's attempted velocity when `SlidingBallConstraint.ActuatorType` is set to `ActuatorType`. |  |

Inherited members are listed on [Constraint](Constraint.md), [Instance](Instance.md).
