# Players

A service that contains presently connected `Player` objects.

Inherits: [Instance](Instance.md)

Service · Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| BubbleChat | bool | read only | Indicates whether or not bubble chat is enabled. |  |
| CharacterAutoLoads | bool | read and write | Indicates whether `Player.Character` will respawn automatically. |  |
| ClassicChat | bool | read only | Whether messages appear in the chat window. |  |
| LocalPlayer | Object | read only | The `Player` that the `LocalScript` is running for. |  |
| MaxPlayers | int | read only | The maximum number of players that can be in a server. |  |
| NumPlayers | int | read only | Returns the number of people in the server at the current time. | Deprecated: use GetPlayers |
| PreferredPlayers | int | read only | The preferred number of players for a server. |  |
| localPlayer | Object | read only | Another name for `LocalPlayer`. | Deprecated: use LocalPlayer |
| numPlayers | int | read only | Returns the number of people in the server at the current time. | Deprecated: use NumPlayers |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Instance GetCharacterAppearanceAsync(int userId)` | Requests a model containing the items worn by the player. | [Not on Playbay yet](../../guide/services.md); Yields |
| `Instance GetFriendsAsync(int userId)` | Requests a list of the user's friends. | [Not on Playbay yet](../../guide/services.md); Yields |
| `string GetNameFromUserIdAsync(int userId)` | Looks up the display name associated with the player's numeric ID. | Yields |
| `Instance GetPlayerByUserId(int userId)` | Returns the `Player` with the given `Player.UserId` if they are in-game. |  |
| `Instance GetPlayerFromCharacter(Instance character)` | Returns the `Player` whose `Player.Character` matches the given instance, or `nil` if one cannot be found. |  |
| `Objects GetPlayers()` | Returns a list of connected players. |  |
| `int GetUserIdFromNameAsync(string userName)` | Requests the user ID for an account name. | [Not on Playbay yet](../../guide/services.md); Yields |
| `Tuple GetUserThumbnailAsync(int userId, ThumbnailType thumbnailType, ThumbnailSize thumbnailSize)` | Requests an image of the player at the specified size. | [Not on Playbay yet](../../guide/services.md); Yields |
| `Instance getPlayerFromCharacter(Instance character)` | Another name for `GetPlayerFromCharacter`. | Deprecated: use GetPlayerFromCharacter |
| `Objects getPlayers()` | Another name for `GetPlayers`. | Deprecated: use GetPlayers |
| `Instance playerFromCharacter(Instance character)` | Another name for `GetPlayerFromCharacter`. | Deprecated: use GetPlayerFromCharacter |
| `Objects players()` | Returns a list of the players in the game. | Deprecated: use GetPlayers |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event PlayerAdded(Instance player)` | Fires when a player enters the game. |  |
| `event PlayerRemoving(Instance player)` | Fires when a player is about to leave the game. |  |

Inherited members are listed on [Instance](Instance.md).
