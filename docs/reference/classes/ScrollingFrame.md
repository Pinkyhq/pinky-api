# ScrollingFrame

`ScrollingFrame` is a special `Frame` type with built-in scrolling interactivity and different ways to customize how the scrolling works.

Inherits: [GuiObject](GuiObject.md) › [GuiBase2d](GuiBase2d.md) › [GuiBase](GuiBase.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AbsoluteWindowSize | Vector2 | read only | The size of the frame, in offsets, without the scroll bars. |  |
| BottomImage | Content | read and write | The image at the bottom of a vertical scroll bar or the right of a horizontal one. |  |
| CanvasPosition | Vector2 | read and write | Reflects the current positional offset of the canvas within the frame, in pixels, and sets the position of scroll bars accordingly. |  |
| CanvasSize | UDim2 | read and write | Determines the size of the scrollable area. |  |
| HorizontalScrollBarInset | ScrollBarInset | read and write | Indicates whether `ScrollingFrame.CanvasSize` is inset by `ScrollingFrame.ScrollBarThickness` on the horizontal axis. |  |
| MidImage | Content | read and write | The image stretched between the two ends of the scroll bar. |  |
| ScrollBarThickness | int | read and write | The thickness of the scroll bars in pixels. |  |
| ScrollingEnabled | bool | read and write | Determines whether scrolling is allowed on the frame. |  |
| TopImage | Content | read and write | The image at the top of a vertical scroll bar or the left of a horizontal one. |  |
| VerticalScrollBarInset | ScrollBarInset | read and write | Indicates whether `ScrollingFrame.CanvasSize` is inset by `ScrollingFrame.ScrollBarThickness` on the vertical axis. |  |
| VerticalScrollBarPosition | VerticalScrollBarPosition | read and write | Indicates whether the vertical scroll bar is positioned to the left or right of the canvas. |  |

Inherited members are listed on [GuiObject](GuiObject.md), [GuiBase2d](GuiBase2d.md), [GuiBase](GuiBase.md), [Instance](Instance.md).
