# Terrain

Represents the terrain grid and provides methods for reading and shaping it.

Inherits: [BasePart](BasePart.md) › [PVInstance](PVInstance.md) › [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| IsSmooth | bool | read only | Returns `true` if the game is using the smooth terrain system. | Deprecated |
| MaxExtents | Region3int16 | read only | Displays the boundaries of the largest possible editable region. |  |
| WaterColor | Color3 | read and write | The tint of `Terrain` water. |  |
| WaterReflectance | float | read and write | Controls how opaque `Terrain` water reflections are. |  |
| WaterTransparency | float | read and write | The transparency of `Terrain` water. |  |
| WaterWaveSize | float | read and write | Sets the maximum height of `Terrain` water waves in studs. |  |
| WaterWaveSpeed | float | read and write | Sets how many times `Terrain` water waves will move up and down per minute. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `bool AutowedgeCell(int x, int y, int z)` | Returns `false` and leaves the cell unchanged. | Deprecated |
| `void AutowedgeCells(Region3int16 region)` | Leaves the cells in the supplied region unchanged. | Deprecated |
| `Vector3 CellCenterToWorld(int x, int y, int z)` | Returns the world position of the center of the terrain cell. |  |
| `Vector3 CellCornerToWorld(int x, int y, int z)` | Returns the position of the lower-left-forward corner of the grid cell. |  |
| `void Clear()` | Clears all terrain. |  |
| `Instance CopyRegion(Region3int16 region)` | Stores a chunk of terrain into a `TerrainRegion` object so it can be loaded back later. |  |
| `int CountCells()` | Returns the number of non-empty cells in the terrain. |  |
| `void FillBall(Vector3 center, float radius, Material material)` | Fills a ball of smooth terrain in a given space. |  |
| `void FillBlock(CoordinateFrame cframe, Vector3 size, Material material)` | Fills a block of smooth terrain with a given location, rotation, size, and material. |  |
| `void FillRegion(Region3 region, float resolution, Material material)` | Fills a `Region3` space with smooth terrain. |  |
| `Tuple GetCell(int x, int y, int z)` | Returns the cell material, block shape, and orientation for a terrain location. | Deprecated |
| `Tuple GetWaterCell(int x, int y, int z)` | Returns whether the cell contains water, along with its flow strength and direction. | Deprecated |
| `void PasteRegion(Instance region, Vector3int16 corner, bool pasteEmptyCells)` | Applies a chunk of terrain to the `Terrain` object. |  |
| `Tuple ReadVoxels(Region3 region, float resolution)` | Returns material and occupancy arrays for a region of terrain. |  |
| `void SetCell(int x, int y, int z, CellMaterial material, CellBlock block, CellOrientation orientation)` | Sets the occupancy and material of a specific terrain voxel. | Deprecated |
| `void SetCells(Region3int16 region, CellMaterial material, CellBlock block, CellOrientation orientation)` | Sets the occupancy and material of all terrain voxels in a specific region. | Deprecated |
| `void SetWaterCell(int x, int y, int z, WaterForce force, WaterDirection direction)` | Sets the specified terrain voxel's material to water and sets its occupancy to `1`. | Deprecated |
| `Vector3 WorldToCell(Vector3 position)` | Returns the grid cell location that contains the position point. |  |
| `Vector3 WorldToCellPreferEmpty(Vector3 position)` | Returns the grid cell location that contains the position point, preferring empty grid cells when position is on a grid edge. |  |
| `Vector3 WorldToCellPreferSolid(Vector3 position)` | Returns the grid cell location that contains the point position, preferring non-empty grid cells when position is on a grid edge. |  |
| `void WriteVoxels(Region3 region, float resolution, Array materials, Array occupancy)` | Fills a region of terrain from material and occupancy arrays. |  |

Inherited members are listed on [BasePart](BasePart.md), [PVInstance](PVInstance.md), [Instance](Instance.md).
