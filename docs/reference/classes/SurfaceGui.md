# SurfaceGui

Container for interface objects that are rendered on the surface of a part.

Inherits: [LayerCollector](LayerCollector.md) › [GuiBase2d](GuiBase2d.md) › [GuiBase](GuiBase.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Active | bool | read and write | Determines whether the interface absorbs input directed at its surface. |  |
| Adornee | Object | read and write | The part on which to display the interface. |  |
| AlwaysOnTop | bool | read and write | Determines whether the `SurfaceGui` will always be rendered on top of other 3D objects. |  |
| CanvasSize | Vector2 | read and write | The size of a "virtual screen" in "virtual pixels" which makes `SurfaceGui` pixel-to-pixel compatible with `ScreenGui`. |  |
| Enabled | bool | read and write | Determines whether the surface interface is displayed. |  |
| Face | NormalId | read and write | The face of the part on which to draw the interface. |  |
| LightInfluence | float | read and write | Controls how much the `SurfaceGui` is influenced by environmental lighting. |  |
| ToolPunchThroughDistance | float | read and write | The distance threshold for passing clicks through the interface to an equipped tool. |  |
| ZOffset | float | read and write | Controls drawing order among interfaces on the same face. |  |

Inherited members are listed on [LayerCollector](LayerCollector.md), [GuiBase2d](GuiBase2d.md), [GuiBase](GuiBase.md), [Instance](Instance.md).
