# ParticleEmitter

A special object that emits customizable 2D particles into the world.

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Acceleration | Vector3 | read and write | Determines the global-axis acceleration of all active particles, measured in studs per second squared. |  |
| Color | ColorSequence | read and write | Determines the color of all active particles over their individual lifetimes. |  |
| Drag | float | read and write | Determines the rate at which particles will lose half their speed through exponential decay. |  |
| EmissionDirection | NormalId | read and write | Determines the face of the object that particles emit from. |  |
| Enabled | bool | read and write | Determines if particles emit from the emitter. |  |
| Lifetime | NumberRange | read and write | Defines a random range of ages for newly emitted particles. |  |
| LightEmission | float | read and write | Determines how much particles' colors are blended with the colors behind them. |  |
| LightInfluence | float | read and write | Determines how much particles are influenced by the environmental light. |  |
| LockedToPart | bool | read and write | Determines whether the particles rigidly move with the part they're being emitted from. |  |
| Rate | float | read and write | Determines the number of particles emitted per second. |  |
| RotSpeed | NumberRange | read and write | Determines the range of angular speeds of emitted particles, measured in degrees per second. |  |
| Rotation | NumberRange | read and write | Determines the range of rotations in degrees for newly emitted particles. |  |
| Size | NumberSequence | read and write | Determines the world size over individual particles' lifetimes. |  |
| Speed | NumberRange | read and write | The range of initial particle speeds in studs per second. |  |
| SpreadAngle | Vector2 | read and write | The range of random emission angles in degrees. |  |
| Texture | Content | read and write | Determines the image rendered on particles. |  |
| Transparency | NumberSequence | read and write | Determines the transparency of particles over their individual lifetimes. |  |
| VelocityInheritance | float | read and write | Determines how much of the parent's velocity is inherited by particles when emitted. |  |
| VelocitySpread | float | read and write | Determines how offset a particle can be fired from the local emitter direction of its parent. |  |
| ZOffset | float | read and write | Offsets rendered particles toward or away from the camera. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void Clear()` | Clears all particles that have been emitted. |  |
| `void Emit(int particleCount)` | Emits a given number of particles. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event OnClearRequested()` | Signals a request to clear the emitter's particles. | Not available to game scripts. `Connect` returns a disconnected connection and `Wait` never resumes. |
| `event OnEmitRequested(int particleCount)` | Signals a request to emit the specified number of particles. | Not available to game scripts. `Connect` returns a disconnected connection and `Wait` never resumes. |

Inherited members are listed on [Instance](Instance.md).
