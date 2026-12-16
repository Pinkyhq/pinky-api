# Path

Holds the result of a path computed by `PathfindingService`.

Inherits: [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Status | PathStatus | read only | The `PathStatus` of the generated `Path`. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `int CheckOcclusionAsync(int start)` | Checks the path for obstructions starting at the supplied point index. | Yields |
| `Array GetPointCoordinates()` | Returns an array of world-space positions along the path. |  |

Inherited members are listed on [Instance](Instance.md).
