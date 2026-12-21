# FloorWire

Stores the settings for a wire between `From` and `To`. The client does not draw the wire.

Inherits: [GuiBase3d](GuiBase3d.md) › [GuiBase](GuiBase.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| CycleOffset | float | read and write | The starting offset of the texture pattern along the wire. |  |
| From | Object | read and write | The object that the `FloorWire` travels from. |  |
| StudsBetweenTextures | float | read and write | The number of studs between each `FloorWire` segment. |  |
| Texture | Content | read and write | Sets the texture to be displayed on the `FloorWire`. |  |
| TextureSize | Vector2 | read and write | Sets the size of the texture used with the `FloorWire`. |  |
| To | Object | read and write | The object that the `FloorWire` travels to. |  |
| Velocity | float | read and write | The speed that the textures flow along the wire. |  |
| WireRadius | float | read and write | The radius of the wire. |  |

Inherited members are listed on [GuiBase3d](GuiBase3d.md), [GuiBase](GuiBase.md), [Instance](Instance.md).
