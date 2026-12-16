# Tool

An object, such as a weapon, that can be equipped by a `Humanoid`.

Inherits: [BackpackItem](BackpackItem.md) › [GuiItem](GuiItem.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| CanBeDropped | bool | read and write | Controls whether the player can drop the tool. |  |
| Enabled | bool | read and write | Determines whether the tool can be used. |  |
| Grip | CoordinateFrame | read and write | Stores the tool's "grip" properties as one `CFrame`. |  |
| GripForward | Vector3 | read and write | The forward direction of the tool's grip. |  |
| GripPos | Vector3 | read and write | The positional offset of the tool's weld matrix. |  |
| GripRight | Vector3 | read and write | The right direction of the tool's grip. |  |
| GripUp | Vector3 | read and write | The upward direction of the tool's grip. |  |
| ManualActivationOnly | bool | read and write | Controls whether the `Tool` can be activated without executing `Tool.Activate`. |  |
| RequiresHandle | bool | read and write | Determines whether a `Tool` functions without a handle. |  |
| ToolTip | string | read and write | Controls the message displayed when the player's mouse hovers over the tool in their backpack. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void Activate()` | Simulates activation of the `Tool`. |  |
| `void Deactivate()` | Simulates deactivation of the `Tool`. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event Activated()` | Fires when the player clicks while the tool is equipped. |  |
| `event Deactivated()` | Fires when the player releases their click while the tool is equipped and activated. |  |
| `event Equipped(Instance mouse)` | Fires when the tool is equipped. |  |
| `event Unequipped()` | Fires when the tool is unequipped. |  |

Inherited members are listed on [BackpackItem](BackpackItem.md), [GuiItem](GuiItem.md), [Instance](Instance.md).
