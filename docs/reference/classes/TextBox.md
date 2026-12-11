# TextBox

Inherits: [GuiObject](GuiObject.md) › [GuiBase2d](GuiBase2d.md) › [GuiBase](GuiBase.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| ClearTextOnFocus | bool | read and write |  |
| Font | Font | read and write |  |
| FontSize | FontSize | read and write | Deprecated: use TextSize |
| MultiLine | bool | read and write |  |
| ShowNativeInput | bool | read and write |  |
| Text | string | read and write |  |
| TextBounds | Vector2 | read only |  |
| TextColor | BrickColor | read and write | Deprecated |
| TextColor3 | Color3 | read and write |  |
| TextFits | bool | read only |  |
| TextScaled | bool | read and write |  |
| TextSize | float | read and write |  |
| TextStrokeColor3 | Color3 | read and write |  |
| TextStrokeTransparency | float | read and write |  |
| TextTransparency | float | read and write |  |
| TextWrap | bool | read and write | Deprecated: use TextWrapped |
| TextWrapped | bool | read and write |  |
| TextXAlignment | TextXAlignment | read and write |  |
| TextYAlignment | TextYAlignment | read and write |  |

## Functions

| Signature | Notes |
| --- | --- |
| `void CaptureFocus()` |  |
| `bool IsFocused()` |  |
| `void ReleaseFocus(bool submitted)` |  |

## Events

| Signature | Notes |
| --- | --- |
| `event FocusLost(bool enterPressed, Instance inputThatCausedFocusLoss)` |  |
| `event Focused()` |  |

Inherited members are listed on [GuiObject](GuiObject.md), [GuiBase2d](GuiBase2d.md), [GuiBase](GuiBase.md), [Instance](Instance.md).
