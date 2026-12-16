# BallSocketConstraint

Forces its two attachments into the same position and allows them to freely rotate about all three axes, with optional limits to restrict both tilt and twist.

Inherits: [Constraint](Constraint.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| LimitsEnabled | bool | read and write | Sets whether the `BallSocketConstraint` sets a limit on rotation based on `BallSocketConstraint.UpperAngle`. |  |
| Radius | float | read and write | The visualized radius of the `BallSocketConstraint`. |  |
| Restitution | float | read and write | Determines how strongly the joint bounces at an angular limit. |  |
| UpperAngle | float | read and write | Sets the upper rotation limit of the `BallSocketConstraint`, as long as `BallSocketConstraint.LimitsEnabled` is `true`. |  |

Inherited members are listed on [Constraint](Constraint.md), [Instance](Instance.md).
