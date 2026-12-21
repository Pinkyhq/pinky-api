# Vector3

Represents a 3D value with a direction and magnitude.

## Constructors

| Signature | Description | Notes |
| --- | --- | --- |
| `Vector3 Vector3.new(x, y, z)` | Returns a `Vector3` from the given `x`, `y`, and `z` components. |  |
| `Vector3 Vector3.FromNormalId(Enum.NormalId normalId)` | Returns a `Vector3` in the given direction. |  |
| `Vector3 Vector3.FromAxis(Enum.Axis axis)` | Returns a `Vector3` for the given axis. |  |

## Properties

| Signature | Description | Notes |
| --- | --- | --- |
| `number Vector3.X` | The X coordinate of the `Vector3`. | Also `x` |
| `number Vector3.Y` | The Y coordinate of the `Vector3`. | Also `y` |
| `number Vector3.Z` | The Z coordinate of the `Vector3`. | Also `z` |
| `Vector3 Vector3.Unit` | A vector of length one pointing in the same direction. | Also `unit` |
| `Number Vector3.Magnitude` | The length of the `Vector3`. | Also `magnitude` |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Vector3 Vector3:Lerp(Vector3 goal, number alpha)` | Returns a `Vector3` linearly interpolated between this `Vector3` and the given goal by the given alpha. | Also `lerp` |
| `number Vector3:Dot(Vector3 other)` | Returns a scalar dot product of the two vectors. |  |
| `Vector3 Vector3:Cross(Vector3 other)` | Returns the cross product of the two vectors. |  |
| `bool Vector3:isClose(Vector3 other [, number epsilon])` | Checks each component against the other vector. For a component `a` of this vector, the allowed difference is `(abs(a) + 1) * abs(epsilon)`. The default `epsilon` is `0.00001`. |  |

## Operators

- `+`
- `-`
- `*`
- `/`
- unary `-`
- `==`
