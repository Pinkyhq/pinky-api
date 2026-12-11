# ParticleEmitter

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| Acceleration | Vector3 | read and write |  |
| Color | ColorSequence | read and write |  |
| Drag | float | read and write |  |
| EmissionDirection | NormalId | read and write |  |
| Enabled | bool | read and write |  |
| Lifetime | NumberRange | read and write |  |
| LightEmission | float | read and write |  |
| LightInfluence | float | read and write |  |
| LockedToPart | bool | read and write |  |
| Rate | float | read and write |  |
| RotSpeed | NumberRange | read and write |  |
| Rotation | NumberRange | read and write |  |
| Size | NumberSequence | read and write |  |
| Speed | NumberRange | read and write |  |
| SpreadAngle | Vector2 | read and write |  |
| Texture | Content | read and write |  |
| Transparency | NumberSequence | read and write |  |
| VelocityInheritance | float | read and write |  |
| VelocitySpread | float | read and write |  |
| ZOffset | float | read and write |  |

## Functions

| Signature | Notes |
| --- | --- |
| `void Clear()` |  |
| `void Emit(int particleCount)` |  |

## Events

| Signature | Notes |
| --- | --- |
| `event OnClearRequested()` |  |
| `event OnEmitRequested(int particleCount)` |  |

Inherited members are listed on [Instance](Instance.md).
