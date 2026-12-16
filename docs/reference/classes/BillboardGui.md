# BillboardGui

Displays an interface in the world that faces the camera.

Inherits: [LayerCollector](LayerCollector.md) › [GuiBase2d](GuiBase2d.md) › [GuiBase](GuiBase.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Active | bool | read and write | Controls whether the descendants will receive input events. |  |
| Adornee | Object | read and write | Sets the target part or attachment that the `BillboardGui` is positioned relative to. |  |
| AlwaysOnTop | bool | read and write | Determines whether the `BillboardGui` will always be rendered on top of other 3D objects. |  |
| Enabled | bool | read and write | Determines whether the billboard is displayed. |  |
| ExtentsOffset | Vector3 | read and write | Offsets the billboard in camera axes using the dimensions of its target. |  |
| ExtentsOffsetWorldSpace | Vector3 | read and write | Offsets the billboard in world axes using the dimensions of its target. |  |
| LightInfluence | float | read and write | Controls how much the `BillboardGui` is influenced by environmental lighting. |  |
| MaxDistance | float | read and write | Controls how far away the `BillboardGui` can be displayed before it stops rendering. |  |
| PlayerToHideFrom | Object | read and write | Used by scripts to hide the `BillboardGui` from a specific player. |  |
| Size | UDim2 | read and write | Controls the size that the `BillboardGui` will have on screen. |  |
| SizeOffset | Vector2 | read and write | A 2D offset in size-relative units that acts like an anchor point. |  |
| StudsOffset | Vector3 | read and write | Determines how the `BillboardGui` is offset from its `BillboardGui.Adornee` in studs, relative to the `Camera` orientation. |  |
| StudsOffsetWorldSpace | Vector3 | read and write | Determines how the `BillboardGui` is offset from its `BillboardGui.Adornee` in studs, relative to the global axes. |  |

Inherited members are listed on [LayerCollector](LayerCollector.md), [GuiBase2d](GuiBase2d.md), [GuiBase](GuiBase.md), [Instance](Instance.md).
