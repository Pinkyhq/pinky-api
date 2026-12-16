# Region3

Describes a rectangular volume in 3D space.

## Constructors

| Signature | Description | Notes |
| --- | --- | --- |
| `Region3 Region3.new(Vector3 min, Vector3 max)` | Returns a `Region3` using the provided vectors as boundaries. |  |

## Properties

| Signature | Description | Notes |
| --- | --- | --- |
| `CFrame Region3.CFrame` | The center location and rotation of the `Region3`. |  |
| `Vector3 Region3.Size` | The 3D size of the `Region3`. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Region3 Region3:ExpandToGrid(number resolution)` | Expands the `Region3` to fit a grid based on the provided resolution. |  |

## Operators

- `==`
