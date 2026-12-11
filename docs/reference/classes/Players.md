# Players

Inherits: [Instance](Instance.md)

Service · Not creatable

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| BubbleChat | bool | read only |  |
| CharacterAutoLoads | bool | read and write |  |
| ClassicChat | bool | read only |  |
| LocalPlayer | Object | read only |  |
| MaxPlayers | int | read only |  |
| NumPlayers | int | read only | Deprecated: use GetPlayers |
| PreferredPlayers | int | read only |  |
| localPlayer | Object | read only | Deprecated: use LocalPlayer |
| numPlayers | int | read only | Deprecated: use NumPlayers |

## Functions

| Signature | Notes |
| --- | --- |
| `Instance GetCharacterAppearanceAsync(int userId)` | [Not on Playbay yet](../../guide/services.md); Yields |
| `Instance GetFriendsAsync(int userId)` | [Not on Playbay yet](../../guide/services.md); Yields |
| `string GetNameFromUserIdAsync(int userId)` | [Not on Playbay yet](../../guide/services.md); Yields |
| `Instance GetPlayerByUserId(int userId)` |  |
| `Instance GetPlayerFromCharacter(Instance character)` |  |
| `Objects GetPlayers()` |  |
| `int GetUserIdFromNameAsync(string userName)` | [Not on Playbay yet](../../guide/services.md); Yields |
| `Tuple GetUserThumbnailAsync(int userId, ThumbnailType thumbnailType, ThumbnailSize thumbnailSize)` | [Not on Playbay yet](../../guide/services.md); Yields |
| `Instance getPlayerFromCharacter(Instance character)` | Deprecated: use GetPlayerFromCharacter |
| `Objects getPlayers()` | Deprecated: use GetPlayers |
| `Instance playerFromCharacter(Instance character)` | Deprecated: use GetPlayerFromCharacter |
| `Objects players()` | Deprecated: use GetPlayers |

## Events

| Signature | Notes |
| --- | --- |
| `event PlayerAdded(Instance player)` |  |
| `event PlayerRemoving(Instance player)` |  |

Inherited members are listed on [Instance](Instance.md).
