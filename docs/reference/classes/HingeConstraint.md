# HingeConstraint

Constrains its attachments to rotate about a single axis.

Inherits: [Constraint](Constraint.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| ActuatorType | ActuatorType | read and write | Sets whether the rotation of the `HingeConstraint` is actuated and, if so, what kind of actuation it uses. |  |
| AngularSpeed | float | read and write | The angular speed at which the servo approaches its target angle. |  |
| AngularVelocity | float | read and write | The angular velocity a `HingeConstraint` with `HingeConstraint.ActuatorType` set to `ActuatorType` will attempt to achieve. |  |
| CurrentAngle | float | read only | The current angle of the `HingeConstraint`. |  |
| LimitsEnabled | bool | read and write | Sets whether the `HingeConstraint` will limit the range of rotation. |  |
| LowerAngle | float | read and write | The minimum rotation angle the `HingeConstraint` will allow if `HingeConstraint.LimitsEnabled` is true. |  |
| MotorMaxAcceleration | float | read and write | The maximum angular acceleration of the motor. |  |
| MotorMaxTorque | float | read and write | The maximum torque the motor can apply. |  |
| Radius | float | read and write | The visualized radius of the `HingeConstraint`. |  |
| Restitution | float | read and write | How elastic `Attachment` connected by a `HingeConstraint` will be when they reach the end of the range when `HingeConstraint.LimitsEnabled` is true. |  |
| ServoMaxTorque | float | read and write | The maximum torque the servo can apply. |  |
| TargetAngle | float | read and write | The target angle a `HingeConstraint` will attempt to rotate to if its `HingeConstraint.ActuatorType` is set to `ActuatorType`. |  |
| UpperAngle | float | read and write | The maximum rotation angle the `HingeConstraint` will allow if `HingeConstraint.LimitsEnabled` is true. |  |

Inherited members are listed on [Constraint](Constraint.md), [Instance](Instance.md).
