# FloorWire

Draws a wire along the floor between its `From` and `To` objects.

Inherits: [GuiBase3d](GuiBase3d.md) › [GuiBase](GuiBase.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| CycleOffset | float | read and write | A decimal number between 0 and 1, through which you can control how far all of the decals are along the wire. |  |
| From | Object | read and write | The object that the `FloorWire` travels from. |  |
| StudsBetweenTextures | float | read and write | The number of studs between each `FloorWire` segment. |  |
| Texture | Content | read and write | Sets the texture to be displayed on the `FloorWire`. |  |
| TextureSize | Vector2 | read and write | Sets the size of the texture used with the `FloorWire`. |  |
| To | Object | read and write | The object that the `FloorWire` travels to. |  |
| Velocity | float | read and write | The speed that the textures flow along the wire. |  |
| WireRadius | float | read and write | The radius of the wire. |  |

Inherited members are listed on [GuiBase3d](GuiBase3d.md), [GuiBase](GuiBase.md), [Instance](Instance.md).
