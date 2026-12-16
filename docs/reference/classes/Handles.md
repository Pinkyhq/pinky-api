# Handles

Places 3D handles around any object that its `Handles.Adornee` is set to.

Inherits: [HandlesBase](HandlesBase.md) › [PartAdornment](PartAdornment.md) › [GuiBase3d](GuiBase3d.md) › [GuiBase](GuiBase.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Faces | Faces | read and write | Selects the faces on which the handles appear. |  |
| Style | HandlesStyle | read and write | Sets the GUI style of the handles. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event MouseButton1Down(NormalId face)` | Fires when the left mouse button goes down on one of the GUI handles. |  |
| `event MouseButton1Up(NormalId face)` | Fires when the left mouse button is released on one of the GUI handles. |  |
| `event MouseDrag(NormalId face, float distance)` | Fires as the pointer moves while the player drags a handle. |  |
| `event MouseEnter(NormalId face)` | Fires when a mouse "enters" the GUI handle. |  |
| `event MouseLeave(NormalId face)` | Fires when the mouse leaves the GUI handle. |  |

Inherited members are listed on [HandlesBase](HandlesBase.md), [PartAdornment](PartAdornment.md), [GuiBase3d](GuiBase3d.md), [GuiBase](GuiBase.md), [Instance](Instance.md).
