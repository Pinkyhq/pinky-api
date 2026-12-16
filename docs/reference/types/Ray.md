# Ray

A starting point and a direction vector for a ray in three dimensions.

## Constructors

| Signature | Description | Notes |
| --- | --- | --- |
| `Ray Ray.new(Vector3 Origin, Vector3 Direction)` | Returns a `Ray` with the given `Origin` and `Direction`. |  |

## Properties

| Signature | Description | Notes |
| --- | --- | --- |
| `Vector3 Ray.Origin` | The position of the origin. |  |
| `Vector3 Ray.Direction` | The direction vector of the `Ray`. |  |
| `Ray Ray.Unit` | The `Ray` with a normalized direction (the direction has a magnitude of `1`). | Also `unit` |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Vector3 Ray:ClosestPoint(Vector3 point)` | Returns the point on the ray nearest to the supplied position. |  |
| `Number Ray:Distance(Vector3 point)` | Returns the distance between the given point and the closest point on the `Ray`. |  |

## Operators

- `==`
