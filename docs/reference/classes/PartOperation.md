# PartOperation

An abstract class that all parts based on solid modeling inherit from.

Inherits: [BasePart](BasePart.md) › [PVInstance](PVInstance.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| CollisionFidelity | CollisionFidelity | not scriptable | Determines how closely the collision shape follows the solid. |  |
| TriangleCount | int | read only | The number of polygons in this solid model. |  |
| UsePartColor | bool | read and write | Sets whether the `PartOperation` can be recolored using inherited color properties. |  |

Inherited members are listed on [BasePart](BasePart.md), [PVInstance](PVInstance.md), [Instance](Instance.md).
