# AssetService

Handles requests about assets and places.

Inherits: [Instance](Instance.md)

Service

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `int CreatePlaceAsync(string placeName, int templatePlaceID, string description = "")` | Requests a copy of the specified template place. | [Not on Playbay yet](../../guide/services.md); Yields |
| `int CreatePlaceInPlayerInventoryAsync(Instance player, string placeName, int templatePlaceID, string description = "")` | Requests a copy of a template place for a player's inventory. | [Not on Playbay yet](../../guide/services.md); Yields |
| `Array GetAssetIdsForPackage(int packageAssetId)` | Requests the IDs of the assets in a package. | [Not on Playbay yet](../../guide/services.md); Yields |
| `Dictionary GetAssetVersions(int placeId, int pageNum)` | Requests a page of saved versions of a place. | [Not on Playbay yet](../../guide/services.md); Yields |
| `int GetCreatorAssetID(int creationID)` | Requests the user ID of the asset's creator. | [Not on Playbay yet](../../guide/services.md); Yields; Deprecated: use MarketplaceService.GetProductInfo |
| `Instance GetGamePlacesAsync()` | Requests the names and IDs of the places in the game. | [Not on Playbay yet](../../guide/services.md); Yields |
| `Dictionary GetPlacePermissions(int placeId)` | Requests the access settings for a place. | [Not on Playbay yet](../../guide/services.md); Yields |
| `bool RevertAsset(int placeId, int versionNumber)` | Requests a return to a specified saved version of a place. | [Not on Playbay yet](../../guide/services.md); Yields |
| `void SavePlaceAsync()` | Requests a save of the current place. | [Not on Playbay yet](../../guide/services.md); Yields |
| `bool SetPlacePermissions(int placeId, AccessType accessType, Array inviteList)` | Requests a change to a place's access level and invitation list. | [Not on Playbay yet](../../guide/services.md); Yields |

Inherited members are listed on [Instance](Instance.md).
