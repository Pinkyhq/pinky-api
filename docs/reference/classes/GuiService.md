# GuiService

Offers numerous properties and methods for working with `GuiObject`, player preferences, and other UI-related tasks.

Inherits: [Instance](Instance.md)

Service · Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AutoSelectGuiEnabled | bool | read and write | Whether gamepad navigation can select an interface object automatically. |  |
| CoreGuiNavigationEnabled | bool | read and write | Whether a gamepad can navigate the built-in interface. |  |
| GuiNavigationEnabled | bool | read and write | Used to enable and disable the default controller GUI navigation. |  |
| IsModalDialog | bool | read only | Indicates whether a modal dialog is visible. | Deprecated |
| IsWindows | bool | read only | Indicates whether the client runs on the desktop system named by this property. | Deprecated |
| MenuIsOpen | bool | read only | Whether the game menu is open. |  |
| SelectedObject | Object | read and write | The `GuiObject` that has navigation focus. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void AddSelectionParent(string selectionName, Instance selectionParent)` | Creates a selection group where gamepad GUI navigation will only consider selectable objects that are within the group. |  |
| `void AddSelectionTuple(string selectionName, Tuple selections)` | Groups the supplied interface objects for navigation. |  |
| `Tuple GetGuiInset()` | Returns the top-left and bottom-right insets for the screen interface in pixels. |  |
| `bool IsTenFootInterface()` | Returns whether the client uses the interface intended for viewing from a distance. |  |
| `void RemoveSelectionGroup(string selectionName)` | Removes a group that was created with `GuiService.AddSelectionParent` or `GuiService.AddSelectionTuple`. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event MenuClosed()` | Fires when the player closes the game menu. |  |
| `event MenuOpened()` | Fires when the player opens the game menu. |  |

Inherited members are listed on [Instance](Instance.md).
