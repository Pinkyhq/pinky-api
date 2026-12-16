# RopeConstraint

Simulates rope dynamics, preventing two attachments from separating further than a defined length.

Inherits: [Constraint](Constraint.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| CurrentDistance | float | read only | The current distance between the constraint's `Attachment`. |  |
| Length | float | read and write | The maximum distance between the rope's attachments. |  |
| Restitution | float | read and write | Elasticity of the `Attachment` connected by the constraint when reaching the maximum defined `RopeConstraint.Length`. |  |
| Thickness | float | read and write | The visualized thickness of the `RopeConstraint`. |  |

Inherited members are listed on [Constraint](Constraint.md), [Instance](Instance.md).
