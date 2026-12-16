# TextBox

A 2D user interface element that displays player-editable text.

Inherits: [GuiObject](GuiObject.md) › [GuiBase2d](GuiBase2d.md) › [GuiBase](GuiBase.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| ClearTextOnFocus | bool | read and write | Determines whether clicking on the `TextBox` will clear its `TextBox.Text` property. |  |
| Font | Font | read and write | Determines the font used to render text. |  |
| FontSize | FontSize | read and write | Determines the font size of a `TextBox` object. | Deprecated: use TextSize |
| MultiLine | bool | read and write | When set to `true`, text inside a `TextBox` is able to move onto multiple lines. |  |
| ShowNativeInput | bool | read and write | Whether to use the device's own text input interface. |  |
| Text | string | read and write | Determines the string rendered by the `TextBox` element. |  |
| TextBounds | Vector2 | read only | The width and height in pixels of the rendered text. |  |
| TextColor | BrickColor | read and write | The color of the text in the box. | Deprecated |
| TextColor3 | Color3 | read and write | The color of the entered text. |  |
| TextFits | bool | read only | Whether the text fits within the constraints of the `TextBox`. |  |
| TextScaled | bool | read and write | Changes whether text is resized to fit within the `TextBox`. |  |
| TextSize | float | read and write | Determine the line height of text in offsets. |  |
| TextStrokeColor3 | Color3 | read and write | Determines the color of the text stroke (outline). |  |
| TextStrokeTransparency | float | read and write | Determines the transparency of the text stroke (outline). |  |
| TextTransparency | float | read and write | Determines the transparency of the rendered text. |  |
| TextWrap | bool | read and write | Whether text wraps onto another line when it reaches the edge of the box. | Deprecated: use TextWrapped |
| TextWrapped | bool | read and write | Determines if text wraps to multiple lines within the `TextBox` element space, truncating excess text. |  |
| TextXAlignment | TextXAlignment | read and write | Determines the horizontal alignment of the rendered text. |  |
| TextYAlignment | TextYAlignment | read and write | Determines the vertical alignment of the rendered text. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void CaptureFocus()` | Forces the client to focus on the `TextBox`. |  |
| `bool IsFocused()` | Whether the `TextBox` has focus. |  |
| `void ReleaseFocus(bool submitted)` | Forces the client to unfocus the `TextBox`. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event FocusLost(bool enterPressed, Instance inputThatCausedFocusLoss)` | Fires when the `TextBox` loses its focus. |  |
| `event Focused()` | Fires when the `TextBox` gains focus. |  |

Inherited members are listed on [GuiObject](GuiObject.md), [GuiBase2d](GuiBase2d.md), [GuiBase](GuiBase.md), [Instance](Instance.md).
