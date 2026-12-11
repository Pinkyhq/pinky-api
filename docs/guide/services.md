# Services

What each service gives a game's scripts on Playbay. Unless a line names the editor, it describes a published game.

| Service | What scripts get |
|---|---|
| HttpService | `JSONEncode`, `JSONDecode`, `UrlEncode` and `GenerateGUID` work. `GetAsync` and `PostAsync` never reach the internet: they fail with `Http requests are not enabled`, or in a place that enables HTTP requests, with `HttpService is not available in this game`. |
| `require(<asset number>)` | Finds no module: `Unable to find module for asset id`. Put the module in the game as a ModuleScript and require that. |
| InsertService | No assets can be loaded yet: `LoadAsset`, `LoadAssetVersion` and the catalog lookups (`GetFreeModels`, `GetFreeDecals`, `GetCollection` and the like) fail. On a player's computer `LoadAsset` is refused, as with `AllowClientInsertModels` off. |
| TeleportService | Players cannot be teleported to another game yet: `Teleport` and the other teleport calls fail, as do `ReserveServer` and `GetPlayerPlaceInstanceAsync`. `GetLocalPlayerTeleportData` returns `nil`. |
| DataStoreService | Data is kept in Playbay's saves for the game. In the editor's play tests every request fails with `You must publish this place to the web to access DataStore.` |
| MarketplaceService | Nothing can be bought yet, so a purchase prompt fails and `ProcessReceipt` is never called. `GetProductInfo`, `GetDeveloperProductsAsync` and GamePassService's `PlayerHasPass` fail. |
| BadgeService | Badges cannot be awarded yet: `AwardBadge` and `UserHasBadge` return `false`. |
| Friends and groups | `IsFriendsWith`, `IsBestFriendsWith` and `IsInGroup` return `false`; `GetRankInGroup` returns `0` and `GetRoleInGroup` returns `"Guest"`. Friend lists (`GetFriendsAsync`, `GetFriendsOnline`) and GroupService's lookups fail. |
| Player names and avatars | `GetNameFromUserIdAsync`, `GetUserIdFromNameAsync`, `GetUserThumbnailAsync` and `GetCharacterAppearanceAsync` fail. |
| Places and assets | Places cannot be saved or created from scripts: `game:SavePlace`, AssetService's `SavePlaceAsync` and `CreatePlaceAsync` fail, and their errors say `Place saving is not available in this game`. AssetService's other lookups and KeyframeSequenceProvider's `GetAnimations` fail. |
| PointsService | Points cannot be awarded or read yet: `AwardPoints`, `GetPointBalance` and `GetGamePointBalance` fail. |
| Chat filtering | Playbay's filter replaces filtered characters with `#`. In the editor, text comes back unchanged. |

A call that fails because its service is not on Playbay names the service: `InsertService is not available in this
game`, or the method's own error with that text inside it, for example `MarketplaceService:getProductInfo() failed
because MarketplaceService is not available in this game`. InsertService's catalog lookups and GamePassService's
`PlayerHasPass` fail with `LuaWebService error`, and account and friends lookups with `Account service is
unavailable`.

The [scripting reference](../reference/index.md) marks each member that needs a service Playbay does not offer yet
as **Not on Playbay yet**.

## Players and places

* A signed-in player's `UserId` is Pinky's own number for that player. A guest is named `Guest <n>` and has the
  `UserId` `-<n>`.
* `game.PlaceId` and `game.CreatorId` are the numbers Playbay gives the game. In the editor's play tests the player
  is named `Player`, with `UserId` 0, and `game.PlaceId` is 0.
