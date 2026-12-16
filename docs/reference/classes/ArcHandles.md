# ArcHandles

The `ArcHandles` object places 3D arc handles around any 3D object that its `PartAdornment.Adornee` is set to.

Inherits: [HandlesBase](HandlesBase.md) › [PartAdornment](PartAdornment.md) › [GuiBase3d](GuiBase3d.md) › [GuiBase](GuiBase.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Axes | Axes | read and write | Sets the current `Axes` `ArcHandles` will show. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event MouseButton1Down(Axis axis)` | Fires when the left mouse button goes down on one of the GUI handles. |  |
| `event MouseButton1Up(Axis axis)` | Fires when the left mouse button is released on one of the GUI handles. |  |
| `event MouseDrag(Axis axis, float relativeAngle, float deltaRadius)` | Fires as the pointer moves while the player drags a rotation handle. |  |
| `event MouseEnter(Axis axis)` | Fires when a mouse "enters" the GUI handle. |  |
| `event MouseLeave(Axis axis)` | Fires when the mouse leaves the GUI handle. |  |

Inherited members are listed on [HandlesBase](HandlesBase.md), [PartAdornment](PartAdornment.md), [GuiBase3d](GuiBase3d.md), [GuiBase](GuiBase.md), [Instance](Instance.md).
