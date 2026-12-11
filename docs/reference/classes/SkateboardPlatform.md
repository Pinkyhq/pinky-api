# SkateboardPlatform

Inherits: [Part](Part.md) › [FormFactorPart](FormFactorPart.md) › [BasePart](BasePart.md) › [PVInstance](PVInstance.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| Controller | Object | read only |  |
| ControllingHumanoid | Object | read only |  |
| Steer | int | read and write |  |
| StickyWheels | bool | read and write |  |
| Throttle | int | read and write |  |

## Functions

| Signature | Notes |
| --- | --- |
| `void ApplySpecificImpulse(Vector3 impulseWorld)` |  |

## Events

| Signature | Notes |
| --- | --- |
| `event Equipped(Instance humanoid, Instance skateboardController)` |  |
| `event MoveStateChanged(MoveState newState, MoveState oldState)` |  |
| `event RemoteCreateMotor6D(Instance humanoid)` |  |
| `event RemoteDestroyMotor6D()` |  |
| `event Unequipped(Instance humanoid)` |  |
| `event equipped(Instance humanoid, Instance skateboardController)` | Deprecated: use Equipped |
| `event unequipped(Instance humanoid)` | Deprecated: use Unequipped |

Inherited members are listed on [Part](Part.md), [FormFactorPart](FormFactorPart.md), [BasePart](BasePart.md), [PVInstance](PVInstance.md), [Instance](Instance.md).
