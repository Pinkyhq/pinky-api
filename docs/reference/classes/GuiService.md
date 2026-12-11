# GuiService

Inherits: [Instance](Instance.md)

Service · Not creatable

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| AutoSelectGuiEnabled | bool | read and write |  |
| CoreGuiNavigationEnabled | bool | read and write |  |
| GuiNavigationEnabled | bool | read and write |  |
| IsModalDialog | bool | read only | Deprecated |
| IsWindows | bool | read only | Deprecated |
| MenuIsOpen | bool | read only |  |
| SelectedObject | Object | read and write |  |

## Functions

| Signature | Notes |
| --- | --- |
| `void AddSelectionParent(string selectionName, Instance selectionParent)` |  |
| `void AddSelectionTuple(string selectionName, Tuple selections)` |  |
| `Tuple GetGuiInset()` |  |
| `bool IsTenFootInterface()` |  |
| `void RemoveSelectionGroup(string selectionName)` |  |

## Events

| Signature | Notes |
| --- | --- |
| `event MenuClosed()` |  |
| `event MenuOpened()` |  |

Inherited members are listed on [Instance](Instance.md).
