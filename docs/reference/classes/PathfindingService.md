# PathfindingService

Used to find logical paths between two points.

Inherits: [Instance](Instance.md)

Service · Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| EmptyCutoff | float | read and write | The occupancy threshold at or below which the path search treats a cell as empty. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Instance ComputeRawPathAsync(Vector3 start, Vector3 finish, float maxDistance)` | Computes a path between the specified positions within the distance limit. | Yields |
| `Instance ComputeSmoothPathAsync(Vector3 start, Vector3 finish, float maxDistance)` | Computes a smoothed path between the specified positions within the distance limit. | Yields |

Inherited members are listed on [Instance](Instance.md).
