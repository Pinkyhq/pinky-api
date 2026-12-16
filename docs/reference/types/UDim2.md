# UDim2

Represents a two-dimensional value where each dimension is composed of a relative scale and an absolute offset.

## Constructors

| Signature | Description | Notes |
| --- | --- | --- |
| `UDim2 UDim2.new(float xScale, int xOffset, float yScale, int yOffset)` | Combines a scale and offset for each axis, supplied separately or as two `UDim` values. |  |
| `UDim2 UDim2.new(UDim x, UDim y)` | Combines a scale and offset for each axis, supplied separately or as two `UDim` values. |  |

## Properties

| Signature | Description | Notes |
| --- | --- | --- |
| `UDim UDim2.X` | The X dimension scale and offset of the `UDim2`. |  |
| `UDim UDim2.Y` | The Y dimension scale and offset of the `UDim2`. |  |
| `UDim UDim2.Height` | The Y dimension scale and offset of the `UDim2`. |  |
| `UDim UDim2.Width` | The X dimension scale and offset of the `UDim2`. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `UDim2 UDim2:Lerp(UDim2 goal, number alpha)` | Returns a `UDim2` interpolated linearly between the value and the given goal. | Also `lerp` |

## Operators

- `+`
- `-`
- unary `-`
- `==`
