# Seat

A part that a character can sit on.

Inherits: [Part](Part.md) › [FormFactorPart](FormFactorPart.md) › [BasePart](BasePart.md) › [PVInstance](PVInstance.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Disabled | bool | read and write | Whether or not the seat is usable. |  |
| Occupant | Object | read only | The humanoid that is sitting in the seat. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event RemoteCreateSeatWeld(Instance humanoid)` | Requests a weld between the seat and the character. |  |
| `event RemoteDestroySeatWeld()` | Requests removal of the weld holding the character in the seat. |  |

Inherited members are listed on [Part](Part.md), [FormFactorPart](FormFactorPart.md), [BasePart](BasePart.md), [PVInstance](PVInstance.md), [Instance](Instance.md).
