# Vector2

Represents a 2D value with direction and magnitude.

## Constructors

| Signature | Description | Notes |
| --- | --- | --- |
| `Vector2 Vector2.new(x, y)` | Returns a `Vector2` from the given x and y components. |  |

## Properties

| Signature | Description | Notes |
| --- | --- | --- |
| `Number Vector2.X` | The x-coordinate of the `Vector2`. | Also `x` |
| `Number Vector2.Y` | The y-coordinate of the `Vector2`. | Also `y` |
| `Vector2 Vector2.unit` | A normalized copy of the `Vector2`. |  |
| `Number Vector2.magnitude` | The length of the `Vector2`. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Vector2 Vector2:lerp(Vector2 v, number alpha)` | Returns a `Vector2` linearly interpolated between this `Vector2` and the given goal by the given alpha. | Also `Lerp` |
| `number Vector2:Dot(Vector2 other)` | Returns a scalar dot product of the two vectors. |  |

## Operators

- `+`
- `-`
- `*`
- `/`
- unary `-`
- `==`
