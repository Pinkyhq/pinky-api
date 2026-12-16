# Explosion

Applies force to `BasePart` within the explosion's `Explosion.BlastRadius`.

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| BlastPressure | float | read and write | Used to determine the amount of force applied to `BasePart` caught in the `Explosion.BlastRadius`. |  |
| BlastRadius | float | read and write | This property determines the radius of the `Explosion`, in studs. |  |
| DestroyJointRadiusPercent | float | read and write | Used to set the proportion of the `Explosion.BlastRadius`, between 0 and 1, within which all joints will be destroyed. |  |
| ExplosionType | ExplosionType | read and write | This property determines how the `Explosion` will interact with `Terrain`. |  |
| Position | Vector3 | read and write | This property is the position of the center of the `Explosion`. |  |
| Visible | bool | read and write | Determines whether the explosion's visual effect appears. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event Hit(Instance part, float distance)` | Fires when the `Explosion` hits a `BasePart` within its `Explosion.BlastRadius`. |  |

Inherited members are listed on [Instance](Instance.md).
