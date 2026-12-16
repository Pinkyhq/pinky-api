# ImageButton

A 2D user interface element that displays an interactive image.

Inherits: [GuiButton](GuiButton.md) › [GuiObject](GuiObject.md) › [GuiBase2d](GuiBase2d.md) › [GuiBase](GuiBase.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Image | Content | read and write | The image content displayed by the `ImageButton` element. |  |
| ImageColor3 | Color3 | read and write | Determines how a rendered image will be colorized. |  |
| ImageRectOffset | Vector2 | read and write | The offset in pixels of the sub-area of an image to be displayed. |  |
| ImageRectSize | Vector2 | read and write | Determines the size in pixels of the sub-area of an image to be displayed. |  |
| ImageTransparency | float | read and write | Determines the transparency of the rendered image. |  |
| IsLoaded | bool | read only | Whether the image has finished loading. |  |
| ScaleType | ScaleType | read and write | Determines how an image will scale if displayed in a UI element whose size differs from the source image. |  |
| SliceCenter | Rect2D | read and write | Sets the slice boundaries of a 9-sliced image. |  |
| TileSize | UDim2 | read and write | Sets the tiling scale of the `ImageButton`. |  |

Inherited members are listed on [GuiButton](GuiButton.md), [GuiObject](GuiObject.md), [GuiBase2d](GuiBase2d.md), [GuiBase](GuiBase.md), [Instance](Instance.md).
