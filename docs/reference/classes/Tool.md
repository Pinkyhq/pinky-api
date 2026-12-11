# Tool

Inherits: [BackpackItem](BackpackItem.md) › [GuiItem](GuiItem.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| CanBeDropped | bool | read and write |  |
| Enabled | bool | read and write |  |
| Grip | CoordinateFrame | read and write |  |
| GripForward | Vector3 | read and write |  |
| GripPos | Vector3 | read and write |  |
| GripRight | Vector3 | read and write |  |
| GripUp | Vector3 | read and write |  |
| ManualActivationOnly | bool | read and write |  |
| RequiresHandle | bool | read and write |  |
| ToolTip | string | read and write |  |

## Functions

| Signature | Notes |
| --- | --- |
| `void Activate()` |  |
| `void Deactivate()` |  |

## Events

| Signature | Notes |
| --- | --- |
| `event Activated()` |  |
| `event Deactivated()` |  |
| `event Equipped(Instance mouse)` |  |
| `event Unequipped()` |  |

Inherited members are listed on [BackpackItem](BackpackItem.md), [GuiItem](GuiItem.md), [Instance](Instance.md).
