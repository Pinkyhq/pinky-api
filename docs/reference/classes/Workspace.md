# Workspace

Inherits: [RootInstance](RootInstance.md) › [Model](Model.md) › [PVInstance](PVInstance.md) › [Instance](Instance.md)

Service · Not creatable

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| AllowThirdPartySales | bool | read and write |  |
| CurrentCamera | Object | read and write |  |
| DistributedGameTime | double | read and write |  |
| FallenPartsDestroyHeight | float | read and write |  |
| FilteringEnabled | bool | read and write |  |
| Gravity | float | read and write |  |
| PGSPhysicsSolverEnabled | bool | not scriptable |  |
| StreamingEnabled | bool | read and write |  |
| Terrain | Object | read only |  |

## Functions

| Signature | Notes |
| --- | --- |
| `Tuple FindPartOnRay(Ray ray, Instance ignoreDescendantsInstance, bool terrainCellsAreCubes, bool ignoreWater)` |  |
| `Tuple FindPartOnRayWithIgnoreList(Ray ray, Objects ignoreDescendantsTable, bool terrainCellsAreCubes, bool ignoreWater)` |  |
| `Tuple FindPartOnRayWithWhitelist(Ray ray, Objects whitelistDescendantsTable, bool ignoreWater)` |  |
| `Objects FindPartsInRegion3(Region3 region, Instance ignoreDescendantsInstance, int maxParts)` |  |
| `Objects FindPartsInRegion3WithIgnoreList(Region3 region, Objects ignoreDescendantsTable, int maxParts)` |  |
| `Objects FindPartsInRegion3WithWhiteList(Region3 region, Objects whitelistDescendantsTable, int maxParts)` |  |
| `int GetNumAwakeParts()` |  |
| `int GetPhysicsThrottling()` |  |
| `double GetRealPhysicsFPS()` |  |
| `bool IsRegion3Empty(Region3 region, Instance ignoreDescendentsInstance)` |  |
| `bool IsRegion3EmptyWithIgnoreList(Region3 region, Objects ignoreDescendentsTable)` |  |
| `void JoinToOutsiders(Objects objects, JointCreationMode jointType)` |  |
| `bool PGSIsEnabled()` |  |
| `void UnjoinFromOutsiders(Objects objects)` |  |
| `Tuple findPartOnRay(Ray ray, Instance ignoreDescendantsInstance, bool terrainCellsAreCubes, bool ignoreWater)` | Deprecated: use FindPartOnRay |
| `Objects findPartsInRegion3(Region3 region, Instance ignoreDescendantsInstance, int maxParts)` | Deprecated: use FindPartsInRegion3 |

Inherited members are listed on [RootInstance](RootInstance.md), [Model](Model.md), [PVInstance](PVInstance.md), [Instance](Instance.md).
