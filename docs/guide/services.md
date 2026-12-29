# Services

What each service gives a game's scripts on Playbay. Unless a line names the editor, it describes a published game.

| Service | What scripts get |
|---|---|
| HttpService | `JSONEncode`, `JSONDecode`, `UrlEncode` and `GenerateGUID` work. `GetAsync` and `PostAsync` fail with `Http requests are not enabled` by default. With HTTP enabled, a client gets `Http requests can only be executed by game server` and the room gets `HttpService is not available in this game`. |
| `require(<asset number>)` | The room can look up a module by number only in the models it ships with. A missing module raises `Unable to find module for asset id`. Put your own module in the game as a ModuleScript and require that. |
| InsertService | In the room, `LoadAsset` can look up only models shipped with the room. On a player's computer the call is refused by default. `LoadAssetVersion` and catalog lookups such as `GetFreeModels`, `GetFreeDecals` and `GetCollection` fail. |
| TeleportService | Players move between published Pinky games, to a chosen server and to reserved servers, with data and a loading screen. See [Teleports](teleports.md). In editor play tests, teleports fail. |
| DataStoreService | Data is kept in Playbay's saves for the game. With a place ID of zero, opening a store on the server fails with `You must publish this place to the web to access DataStore.` The request budget can still be read. |
| MarketplaceService | Nothing can be bought yet, so a purchase prompt fails and `ProcessReceipt` is never called. `PlayerOwnsAsset` returns `false` for guests and fails for signed-in players in the room. For assets, `GetProductInfo` can look up the current place on a player's computer or an avatar item in a room with the avatar catalog. `GetDeveloperProductsAsync` and GamePassService's `PlayerHasPass` fail. |
| BadgeService | Badges cannot be awarded yet: `AwardBadge` and `UserHasBadge` return `false`. |
| Friends and groups | `IsFriendsWith` is true for two signed-in players in the same room who are friends on Playbay, and false for anyone else, a player in another room included; in the editor's play tests it is always false. `IsBestFriendsWith` and `IsInGroup` return `false`; `GetRankInGroup` returns `0` and `GetRoleInGroup` returns `"Guest"`. Friend lists (`GetFriendsAsync`, `GetFriendsOnline`) and GroupService's lookups fail. |
| Player names and avatars | In the room, `GetNameFromUserIdAsync` returns a signed-in player's display name from when they last joined a Pinky game. An unknown number gives `Players:GetNameFromUserId() failed because of an unknown error.` The lookup fails on the client and in editor play tests. In the room `GetCharacterAppearanceAsync` gives a model of what a signed-in player wears, whether they are here or not. `GetUserIdFromNameAsync` fails. On the server or client, `GetUserThumbnailAsync` returns a picture address and `true`. Assign the address to `ImageLabel.Image`. |
| Places and assets | Places cannot be saved or created from scripts: `game:SavePlace`, AssetService's `SavePlaceAsync` and `CreatePlaceAsync` fail, and their errors say `Place saving is not available in this game`. AssetService's other lookups and KeyframeSequenceProvider's `GetAnimations` fail. |
| PointsService | In the room, `AwardPoints` changes a signed-in player's game and total points by a nonzero amount. The award must reach the room during play or less than 60 seconds after the player leaves. `GetGamePointBalance` and `GetPointBalance` read the two balances. These three calls fail in editor play tests. `GetAwardablePoints` always returns `2147483647`. |
| Chat filtering | Playbay's filter replaces filtered characters with `#`. In the editor, text comes back unchanged. |
| Chat from a LocalScript | `SayMessageRequest` sends a line only if the player typed or pasted its letters into a text box since the last line. Words a script adds itself are refused, apart from `/t ` and `/w <player name> ` at the start. |

A call that fails because its service is not on Playbay names the service: `InsertService is not available in this
game`, or the method's own error with that text inside it, for example `MarketplaceService:getProductInfo() failed
because MarketplaceService is not available in this game`. InsertService's catalog lookups and GamePassService's
`PlayerHasPass` fail with `LuaWebService error`, and the other account and friends lookups with
`Account service is unavailable`.

The [scripting reference](../reference/index.md) marks each member that needs a service Playbay does not offer yet
as **Not on Playbay yet**.

## Players and places

* When Playbay gives a player a number for the Pinky family of games, that number is their `UserId` across
  those games. Without it, even a positive `UserId` can be local to one room.
* A guest is named `Guest <n>` and has the `UserId` `-<n>`.
* `game.PlaceId` and `game.CreatorId` are the numbers Playbay gives the game.
* In the editor, **Play** names the player `Player`. A separate test names the players `Player1`, `Player2` and
  so on. In both tests, each player's `UserId` and `game.PlaceId` are 0.
