# CellId

Identifies a cell by its coordinates and the terrain it belongs to.

## Constructors

| Signature | Description | Notes |
| --- | --- | --- |
| `CellId CellId.new(number x, number y, number z, Instance terrain)` | Builds a cell identifier from three coordinates and a terrain object. |  |

## Properties

| Signature | Description | Notes |
| --- | --- | --- |
| `bool CellId.IsNil` | Whether the identifier is empty. |  |
| `Vector3 CellId.Location` | The coordinates of the cell. |  |
| `Instance CellId.TerrainPart` | The terrain containing the cell. |  |

## Operators

- `==`
