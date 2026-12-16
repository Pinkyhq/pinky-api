# AlignOrientation

Applies torque to align the orientations of two attachments.

Inherits: [Constraint](Constraint.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| MaxAngularVelocity | float | read and write | Maximum angular velocity the constraint can use to reach its goal. |  |
| MaxTorque | float | read and write | Maximum torque the constraint can use to reach its goal. |  |
| PrimaryAxisOnly | bool | read and write | Determines how the constraint's axes are affected by torque. |  |
| ReactionTorqueEnabled | bool | read and write | Whether the constraint applies torque only to `Constraint.Attachment0`, or to both attachments in equal and opposite directions. |  |
| Responsiveness | float | read and write | Controls how quickly the constraint reaches its goal. |  |
| RigidityEnabled | bool | read and write | Whether torque is dependent on other properties, or if the physics solver reacts as quickly as possible to complete the alignment. |  |

Inherited members are listed on [Constraint](Constraint.md), [Instance](Instance.md).
