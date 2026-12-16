# TextFilterResult

Represents the result of a call to `TextService.FilterStringAsync`, used to distribute a filtered string accordingly.

Inherits: [Instance](Instance.md)

Not creatable

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `string GetChatForUserAsync(int toUserId)` | Returns the text in a properly filtered manner for the specified `Player.UserId`. | Yields |
| `string GetNonChatStringForBroadcastAsync()` | Returns the text in a properly filtered manner for all users. | Yields |
| `string GetNonChatStringForUserAsync(int toUserId)` | Returns the text in a properly filtered manner for the specified `Player.UserId` based on age and other details. | Yields |

Inherited members are listed on [Instance](Instance.md).
