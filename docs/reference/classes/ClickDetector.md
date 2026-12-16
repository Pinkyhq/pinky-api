# ClickDetector

Detects clicks and pointer movement on its parent.

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| CursorIcon | Content | read and write | The cursor image shown while pointing at the detector's parent. |  |
| MaxActivationDistance | float | read and write | The maximum distance from which a player can interact with the detector. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event MouseClick(Instance playerWhoClicked)` | Fires when a player clicks the detector's parent within the activation distance. |  |
| `event MouseHoverEnter(Instance playerWhoHovered)` | Fires when a player's pointer moves onto the detector's parent. |  |
| `event MouseHoverLeave(Instance playerWhoHovered)` | Fires when a player's pointer moves off the detector's parent. |  |
| `event RightMouseClick(Instance playerWhoClicked)` | Fires when a player right-clicks the detector's parent. |  |
| `event mouseClick(Instance playerWhoClicked)` | Another name for `MouseClick`. | Deprecated: use MouseClick |

Inherited members are listed on [Instance](Instance.md).
