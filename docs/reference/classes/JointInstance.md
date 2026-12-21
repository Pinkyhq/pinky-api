# JointInstance

The base class for joints.

Inherits: [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| C0 | CoordinateFrame | read and write | The joint's position and orientation relative to `Part0`. |  |
| C1 | CoordinateFrame | read and write | The joint's position and orientation relative to `Part1`. |  |
| Part0 | Object | read and write | The first `BasePart` that the joint connects. |  |
| Part1 | Object | read and write | The second `BasePart` that the joint connects. |  |
| part1 | Object | read and write | Another name for `Part1`. | Deprecated: use Part1 |

Inherited members are listed on [Instance](Instance.md).
