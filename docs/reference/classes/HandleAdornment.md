# HandleAdornment

An abstract class inherited by 3D handle adornments.

Inherits: [PVAdornment](PVAdornment.md) › [GuiBase3d](GuiBase3d.md) › [GuiBase](GuiBase.md) › [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AlwaysOnTop | bool | read and write | Forces this adornment to render on top of all 3D objects in the workspace. |  |
| CFrame | CoordinateFrame | read and write | The position and rotation of the object relative to its `PVAdornment.Adornee`. |  |
| SizeRelativeOffset | Vector3 | read and write | The positional offset of the adornment based on the adornee's `BasePart.Size`. |  |
| ZIndex | int | read and write | Determines the draw order of this `HandleAdornment` when `HandleAdornment.AlwaysOnTop` is `true`. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event MouseButton1Down()` | Fires when a player presses down on their left mouse button while hovering over the adornment. |  |
| `event MouseButton1Up()` | Fires when a player releases their left mouse button while hovering over the adornment. |  |
| `event MouseEnter()` | Fires when a player moves their mouse over the adornment. |  |
| `event MouseLeave()` | Fires when a player moves their mouse out of the adornment. |  |

Inherited members are listed on [PVAdornment](PVAdornment.md), [GuiBase3d](GuiBase3d.md), [GuiBase](GuiBase.md), [Instance](Instance.md).
