# SkateboardPlatform

A `SkateboardPlatform` can be used to create a skateboard.

Inherits: [Part](Part.md) › [FormFactorPart](FormFactorPart.md) › [BasePart](BasePart.md) › [PVInstance](PVInstance.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Controller | Object | read only | The `SkateboardPlatform`'s active `SkateboardController`. |  |
| ControllingHumanoid | Object | read only | The `Humanoid` that is controlling the `SkateboardPlatform`. |  |
| Steer | int | read and write | The direction of movement, tied to the keys A and D. |  |
| StickyWheels | bool | read and write | If true, wheels won't roll without user input. |  |
| Throttle | int | read and write | The direction of movement, tied to the keys W and S. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void ApplySpecificImpulse(Vector3 impulseWorld)` | Changes the board's velocity by the supplied world-space impulse per unit mass. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event Equipped(Instance humanoid, Instance skateboardController)` | Fires when the skateboard is equipped. |  |
| `event MoveStateChanged(MoveState newState, MoveState oldState)` | Fires when the `SkateboardPlatform`'s `SkateboardPlatform.ControllingHumanoid` changes the force being used on the `SkateboardPlatform`. |  |
| `event RemoteCreateMotor6D(Instance humanoid)` | Requests a motor joint between the rider and the board. | Not available to game scripts. `Connect` returns a disconnected connection and `Wait` never resumes. |
| `event RemoteDestroyMotor6D()` | Requests removal of the motor joint between the rider and the board. | Not available to game scripts. `Connect` returns a disconnected connection and `Wait` never resumes. |
| `event Unequipped(Instance humanoid)` | Fires whenever the skateboard is unequipped. |  |
| `event equipped(Instance humanoid, Instance skateboardController)` | Another name for `Equipped`. | Deprecated: use Equipped |
| `event unequipped(Instance humanoid)` | Another name for `Unequipped`. | Deprecated: use Unequipped |

Inherited members are listed on [Part](Part.md), [FormFactorPart](FormFactorPart.md), [BasePart](BasePart.md), [PVInstance](PVInstance.md), [Instance](Instance.md).
