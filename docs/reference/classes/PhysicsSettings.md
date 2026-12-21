# PhysicsSettings

Stores simulation and display settings. `AllowSleep` applies to the simulation and
`ShowDecompositionGeometry` affects solid models. Setting a display flag alone does not guarantee
that the corresponding overlay is available.

Inherits: [Instance](Instance.md)

Service

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AllowSleep | bool | read and write | When set to true, physically simulated objects will stop being simulated if they have little to no motion for a set period of time. |  |
| AreAnchorsShown | bool | read and write | Whether to outline anchored parts. |  |
| AreAssembliesShown | bool | read and write | Whether to distinguish assemblies by color. |  |
| AreAwakePartsHighlighted | bool | read and write | Whether to highlight parts that are awake. |  |
| AreBodyTypesShown | bool | read and write | Whether to outline parts according to their physics body type. |  |
| AreContactPointsShown | bool | read and write | Whether to display the contact points between parts. |  |
| AreJointCoordinatesShown | bool | read and write | Whether to display coordinate axes at joints. |  |
| AreMechanismsShown | bool | read and write | Whether to distinguish mechanisms by color. |  |
| AreModelCoordsShown | bool | read and write | The display setting for model coordinates. |  |
| AreOwnersShown | bool | read and write | Whether to color parts by their network owner. |  |
| ArePartCoordsShown | bool | read and write | The display setting for part coordinates. |  |
| AreRegionsShown | bool | read and write | Whether to display the simulation region around each character. |  |
| AreUnalignedPartsShown | bool | read and write | Whether to outline parts that are off the grid. |  |
| AreWorldCoordsShown | bool | read and write | The display setting for world coordinates. |  |
| IsReceiveAgeShown | bool | read and write | The display setting for the time since a part's last physics update. |  |
| IsTreeShown | bool | read and write | Whether to display the tree of joint connections. |  |
| ParallelPhysics | bool | read and write | The setting for parallel physics simulation. |  |
| PhysicsEnvironmentalThrottle | EnviromentalPhysicsThrottle | read and write | The stored setting for throttling environmental physics updates. |  |
| ShowDecompositionGeometry | bool | read and write | Whether to display the collision shapes of solid models. |  |
| ThrottleAdjustTime | double | read and write | The interval between adjustments to physics throttling. |  |
| UseCSGv2 | bool | read and write | The stored choice of solid modeling solver. |  |

Inherited members are listed on [Instance](Instance.md).
