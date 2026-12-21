# Workspace

Holds the objects in the game world.

Inherits: [RootInstance](RootInstance.md) › [Model](Model.md) › [PVInstance](PVInstance.md) › [Instance](Instance.md)

Service · Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AllowThirdPartySales | bool | read and write | The purchase prompt's setting for sales by other creators. Purchases are unavailable. |  |
| CurrentCamera | Object | read and write | The `Camera` object being used by the local player. |  |
| DistributedGameTime | double | read and write | The amount of time, in seconds, that the game has been running. |  |
| FallenPartsDestroyHeight | float | read only | The height below which falling parts are removed from the world. |  |
| FilteringEnabled | bool | read only | Indicates that the server filters changes from clients. Filtering stays enabled. |  |
| Gravity | float | read and write | Determines the acceleration due to gravity applied to falling `BasePart`. |  |
| PGSPhysicsSolverEnabled | bool | not scriptable | Whether the projected Gauss-Seidel physics solver is enabled. |  |
| StreamingEnabled | bool | read and write | Stores the streaming preference. Turning it on does not enable streaming of the place. |  |
| Terrain | Object | read only | A reference to the `Terrain` object parented to the `Workspace`. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Tuple FindPartOnRay(Ray ray, Instance ignoreDescendantsInstance, bool terrainCellsAreCubes, bool ignoreWater)` | Returns the first part hit by the ray, the hit position, surface normal, and material. |  |
| `Tuple FindPartOnRayWithIgnoreList(Ray ray, Objects ignoreDescendantsTable, bool terrainCellsAreCubes, bool ignoreWater)` | Casts a ray while skipping the listed objects and their descendants. |  |
| `Tuple FindPartOnRayWithWhitelist(Ray ray, Objects whitelistDescendantsTable, bool ignoreWater)` | Casts a ray against only the listed objects and their descendants. |  |
| `Objects FindPartsInRegion3(Region3 region, Instance ignoreDescendantsInstance, int maxParts)` | Returns parts intersecting the region, up to the requested count. |  |
| `Objects FindPartsInRegion3WithIgnoreList(Region3 region, Objects ignoreDescendantsTable, int maxParts)` | Finds parts in the region while skipping the listed objects and their descendants. |  |
| `Objects FindPartsInRegion3WithWhiteList(Region3 region, Objects whitelistDescendantsTable, int maxParts)` | Finds parts in the region among the listed objects and their descendants. |  |
| `int GetNumAwakeParts()` | Returns the number of parts awake in the physics simulation. |  |
| `int GetPhysicsThrottling()` | Returns the percentage of real time simulated by physics. |  |
| `double GetRealPhysicsFPS()` | Returns the number of physics frames simulated per second. |  |
| `bool IsRegion3Empty(Region3 region, Instance ignoreDescendentsInstance)` | Checks whether the region contains no parts after applying the exclusion. |  |
| `bool IsRegion3EmptyWithIgnoreList(Region3 region, Objects ignoreDescendentsTable)` | Checks whether the region is empty after excluding the listed objects and their descendants. |  |
| `void JoinToOutsiders(Objects objects, JointCreationMode jointType)` | Creates joints between the selected parts and touching parts outside the selection. |  |
| `bool PGSIsEnabled()` | Returns `true` if the game has the PGS Physics solver enabled. |  |
| `void UnjoinFromOutsiders(Objects objects)` | Breaks joints between the specified parts and parts outside the group. |  |
| `Tuple findPartOnRay(Ray ray, Instance ignoreDescendantsInstance, bool terrainCellsAreCubes, bool ignoreWater)` | Another name for `FindPartOnRay`. | Deprecated: use FindPartOnRay |
| `Objects findPartsInRegion3(Region3 region, Instance ignoreDescendantsInstance, int maxParts)` | Another name for `FindPartsInRegion3`. | Deprecated: use FindPartsInRegion3 |

Inherited members are listed on [RootInstance](RootInstance.md), [Model](Model.md), [PVInstance](PVInstance.md), [Instance](Instance.md).
