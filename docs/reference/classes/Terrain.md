# Terrain

Inherits: [BasePart](BasePart.md) › [PVInstance](PVInstance.md) › [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| IsSmooth | bool | read only | Deprecated |
| MaxExtents | Region3int16 | read only |  |
| WaterColor | Color3 | read and write |  |
| WaterReflectance | float | read and write |  |
| WaterTransparency | float | read and write |  |
| WaterWaveSize | float | read and write |  |
| WaterWaveSpeed | float | read and write |  |

## Functions

| Signature | Notes |
| --- | --- |
| `bool AutowedgeCell(int x, int y, int z)` | Deprecated |
| `void AutowedgeCells(Region3int16 region)` | Deprecated |
| `Vector3 CellCenterToWorld(int x, int y, int z)` |  |
| `Vector3 CellCornerToWorld(int x, int y, int z)` |  |
| `void Clear()` |  |
| `Instance CopyRegion(Region3int16 region)` |  |
| `int CountCells()` |  |
| `void FillBall(Vector3 center, float radius, Material material)` |  |
| `void FillBlock(CoordinateFrame cframe, Vector3 size, Material material)` |  |
| `void FillRegion(Region3 region, float resolution, Material material)` |  |
| `Tuple GetCell(int x, int y, int z)` | Deprecated |
| `Tuple GetWaterCell(int x, int y, int z)` | Deprecated |
| `void PasteRegion(Instance region, Vector3int16 corner, bool pasteEmptyCells)` |  |
| `Tuple ReadVoxels(Region3 region, float resolution)` |  |
| `void SetCell(int x, int y, int z, CellMaterial material, CellBlock block, CellOrientation orientation)` | Deprecated |
| `void SetCells(Region3int16 region, CellMaterial material, CellBlock block, CellOrientation orientation)` | Deprecated |
| `void SetWaterCell(int x, int y, int z, WaterForce force, WaterDirection direction)` | Deprecated |
| `Vector3 WorldToCell(Vector3 position)` |  |
| `Vector3 WorldToCellPreferEmpty(Vector3 position)` |  |
| `Vector3 WorldToCellPreferSolid(Vector3 position)` |  |
| `void WriteVoxels(Region3 region, float resolution, Array materials, Array occupancy)` |  |

Inherited members are listed on [BasePart](BasePart.md), [PVInstance](PVInstance.md), [Instance](Instance.md).
