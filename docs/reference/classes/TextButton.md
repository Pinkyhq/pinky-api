# TextButton

A 2D user interface element that displays interactive text.

Inherits: [GuiButton](GuiButton.md) › [GuiObject](GuiObject.md) › [GuiBase2d](GuiBase2d.md) › [GuiBase](GuiBase.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Font | Font | read and write | Determines the font used to render text. |  |
| FontSize | FontSize | read and write | Determines the font size to be used. | Deprecated: use TextSize |
| Text | string | read and write | Determines the string rendered by the `TextButton`. |  |
| TextBounds | Vector2 | read only | The width and height in pixels of the rendered text. |  |
| TextColor | BrickColor | read and write | Determines the color of text. | Deprecated |
| TextColor3 | Color3 | read and write | Determines the color of rendered text. |  |
| TextFits | bool | read only | A boolean representation of whether the button's text fits within the size of it. |  |
| TextScaled | bool | read and write | Changes whether text is resized to fit within the `TextButton`. |  |
| TextSize | float | read and write | Determines the line height of text in offsets. |  |
| TextStrokeColor3 | Color3 | read and write | Determines the color of the text stroke (outline). |  |
| TextStrokeTransparency | float | read and write | Determines the transparency of the text stroke (outline). |  |
| TextTransparency | float | read and write | Determines the transparency of rendered text. |  |
| TextWrap | bool | read and write | Determines whether or not text should wrap at the edges of the `TextButton` element's space. | Deprecated: use TextWrapped |
| TextWrapped | bool | read and write | Determines if text wraps to multiple lines within the `TextButton` element's space, truncating excess text. |  |
| TextXAlignment | TextXAlignment | read and write | Determines the horizontal alignment of rendered text. |  |
| TextYAlignment | TextYAlignment | read and write | Determines the vertical alignment of rendered text. |  |

Inherited members are listed on [GuiButton](GuiButton.md), [GuiObject](GuiObject.md), [GuiBase2d](GuiBase2d.md), [GuiBase](GuiBase.md), [Instance](Instance.md).
