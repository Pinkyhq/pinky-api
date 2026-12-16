# Debris

Allows scheduling the guaranteed destruction of an object without yielding.

Inherits: [Instance](Instance.md)

Service

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| MaxItems | int | read and write | The maximum number of items that can be assigned to the `Debris` service at one time. | Deprecated |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void AddItem(Instance item, double lifetime)` | Schedules a given `Instance` for destruction within the specified lifetime. |  |
| `void addItem(Instance item, double lifetime)` | Another name for `AddItem`. | Deprecated |

Inherited members are listed on [Instance](Instance.md).
