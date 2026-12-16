# Motor

Makes a movable `JointInstance` between two parts.

Inherits: [JointInstance](JointInstance.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| CurrentAngle | float | read and write | Displays the current rotation of the motor in radians. |  |
| DesiredAngle | float | read and write | The desired angle to turn the motor to in radians. |  |
| MaxVelocity | float | read and write | The maximum angle in radians the motor can move toward `DesiredAngle` per physics step. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void SetDesiredAngle(float value)` | Sets `Motor.DesiredAngle` of the motor. |  |

Inherited members are listed on [JointInstance](JointInstance.md), [Instance](Instance.md).
