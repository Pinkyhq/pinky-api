# HopperBin

A selectable backpack item with a script or built-in action.

Inherits: [BackpackItem](BackpackItem.md) › [GuiItem](GuiItem.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Active | bool | read and write | Whether the item is active. |  |
| BinType | BinType | read and write | Selects the action associated with the item. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event Deselected()` | Fires when the player deselects the item. |  |
| `event ReplicatedSelected()` | Relays selection of the item to the player controlling the character. | Not available to game scripts. `Connect` returns a disconnected connection and `Wait` never resumes. |
| `event Selected(Instance mouse)` | Fires when a script item is selected and supplies the player's mouse. |  |

Inherited members are listed on [BackpackItem](BackpackItem.md), [GuiItem](GuiItem.md), [Instance](Instance.md).
