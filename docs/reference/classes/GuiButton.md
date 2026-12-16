# GuiButton

An abstract class for interactive 2D user interface elements.

Inherits: [GuiObject](GuiObject.md) › [GuiBase2d](GuiBase2d.md) › [GuiBase](GuiBase.md) › [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AutoButtonColor | bool | read and write | Determines whether the button automatically changes color when the mouse hovers over or clicks on it. |  |
| Modal | bool | read and write | If `true` while the GUI element is visible, the mouse will not be locked unless the right mouse button is down. |  |
| Selected | bool | read and write | A boolean property which indicates whether the object has been selected. |  |
| Style | ButtonStyle | read and write | Sets the style of the `GuiButton` based on a list of pre-determined styles. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event MouseButton1Click()` | Fires when the user's mouse fully left clicks the `GuiButton`. |  |
| `event MouseButton1Down(int x, int y)` | Fires when the user presses their left mouse button down on the `GuiButton`. |  |
| `event MouseButton1Up(int x, int y)` | Fires when the user releases their left mouse button off of the `GuiButton`. |  |
| `event MouseButton2Click()` | Fires when the user's mouse fully right clicks the `GuiButton`. |  |
| `event MouseButton2Down(int x, int y)` | Fires when the user presses their right mouse button down on the `GuiButton`. |  |
| `event MouseButton2Up(int x, int y)` | Fires when the user releases their right mouse button off of the `GuiButton`. |  |

Inherited members are listed on [GuiObject](GuiObject.md), [GuiBase2d](GuiBase2d.md), [GuiBase](GuiBase.md), [Instance](Instance.md).
