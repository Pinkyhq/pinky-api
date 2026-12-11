# Vector3

## Constructors

| Signature | Notes |
| --- | --- |
| `Vector3 Vector3.new(x, y, z)` |  |
| `Vector3 Vector3.FromNormalId(Enum.NormalId normalId)` |  |
| `Vector3 Vector3.FromAxis(Enum.Axis axis)` |  |

## Properties

| Signature | Notes |
| --- | --- |
| `number Vector3.X` | Also `x` |
| `number Vector3.Y` | Also `y` |
| `number Vector3.Z` | Also `z` |
| `Vector3 Vector3.Unit` | Also `unit` |
| `Number Vector3.Magnitude` | Also `magnitude` |

## Functions

| Signature | Notes |
| --- | --- |
| `Vector3 Vector3:Lerp(Vector3 goal, number alpha)` | Also `lerp` |
| `number Vector3:Dot(Vector3 other)` |  |
| `Vector3 Vector3:Cross(Vector3 other)` |  |
| `bool Vector3:isClose(Vector3 other [, number epsilon])` |  |

## Operators

- `+`
- `-`
- `*`
- `/`
- unary `-`
- `==`
