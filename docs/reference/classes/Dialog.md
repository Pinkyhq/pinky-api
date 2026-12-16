# Dialog

Creates NPC billboard-style dialog bubbles.

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| BehaviorType | DialogBehaviorType | read and write | Sets whether the `Dialog` can be used by multiple players at once. |  |
| ConversationDistance | float | read and write | The furthest distance that a player can be from the `Dialog`'s parent to start a conversation. |  |
| GoodbyeChoiceActive | bool | read and write | Toggles whether the goodbye option will be displayed. |  |
| GoodbyeDialog | string | read and write | Sets the sentence that the dialog will show to the player when the chat ends. |  |
| InUse | bool | read and write | If true, this dialog is being used by at least one player. |  |
| InitialPrompt | string | read and write | Sets the first sentence that the dialog will show to the player, once a chat is commenced. |  |
| Purpose | DialogPurpose | read and write | Sets the icon that the initial dialog displays. |  |
| Tone | DialogTone | read and write | Sets the color of the NPC's speech bubble. |  |
| TriggerDistance | float | read and write | Sets the maximum distance that a dialog can be triggered from. |  |
| TriggerOffset | Vector3 | read and write | Sets the offset of the dialog relative to the dialog's parent. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Objects GetCurrentPlayers()` | Lists the players using this dialog. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event DialogChoiceSelected(Instance player, Instance dialogChoice)` | Fires when a player chooses something to say, through a `Dialog` instance. |  |

Inherited members are listed on [Instance](Instance.md).
