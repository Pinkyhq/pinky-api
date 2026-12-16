# SpringConstraint

Simulates spring and damper behavior between two attachments.

Inherits: [Constraint](Constraint.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Coils | float | read and write | The number of coils visualized on the `SpringConstraint`. |  |
| CurrentLength | float | read only | The distance between the spring's two attachments. |  |
| Damping | float | read and write | Damping constant for the `SpringConstraint`. |  |
| FreeLength | float | read and write | Natural resting length of the spring. |  |
| LimitsEnabled | bool | read and write | Sets whether the `SpringConstraint` enforces a minimum and maximum length. |  |
| MaxForce | float | read and write | The maximum force the `SpringConstraint` can apply on its `Attachment`. |  |
| MaxLength | float | read and write | The maximum separation the `SpringConstraint` will allow if `SpringConstraint.LimitsEnabled` is true. |  |
| MinLength | float | read and write | The minimum separation the `SpringConstraint` will allow if `SpringConstraint.LimitsEnabled` is true. |  |
| Radius | float | read and write | The visualized radius of the spring's coils. |  |
| Stiffness | float | read and write | The strength of the spring. |  |
| Thickness | float | read and write | The visualized thickness of the spring's coils. |  |

Inherited members are listed on [Constraint](Constraint.md), [Instance](Instance.md).
