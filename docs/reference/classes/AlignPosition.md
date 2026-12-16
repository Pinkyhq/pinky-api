# AlignPosition

Applies force to bring two attachments together.

Inherits: [Constraint](Constraint.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| ApplyAtCenterOfMass | bool | read and write | Whether to apply force at the center of mass of the first attachment's parent. |  |
| MaxForce | float | read and write | Maximum force magnitude the constraint can apply to achieve its goal. |  |
| MaxVelocity | float | read and write | Maximum speed the attachments can move when converging. |  |
| ReactionForceEnabled | bool | read and write | Whether the constraint applies force only to `Constraint.Attachment0`, or to both attachments in equal and opposite directions. |  |
| Responsiveness | float | read and write | Controls how quickly the constraint reaches its goal. |  |
| RigidityEnabled | bool | read and write | Whether force is dependent on other properties, or if the physics solver reacts as quickly as possible to complete the alignment. |  |

Inherited members are listed on [Constraint](Constraint.md), [Instance](Instance.md).
