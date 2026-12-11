# AssetService

Inherits: [Instance](Instance.md)

Service

## Functions

| Signature | Notes |
| --- | --- |
| `int CreatePlaceAsync(string placeName, int templatePlaceID, string description = "")` | [Not on Playbay yet](../../guide/services.md); Yields |
| `int CreatePlaceInPlayerInventoryAsync(Instance player, string placeName, int templatePlaceID, string description = "")` | [Not on Playbay yet](../../guide/services.md); Yields |
| `Array GetAssetIdsForPackage(int packageAssetId)` | [Not on Playbay yet](../../guide/services.md); Yields |
| `Dictionary GetAssetVersions(int placeId, int pageNum)` | [Not on Playbay yet](../../guide/services.md); Yields |
| `int GetCreatorAssetID(int creationID)` | [Not on Playbay yet](../../guide/services.md); Yields; Deprecated: use MarketplaceService.GetProductInfo |
| `Instance GetGamePlacesAsync()` | [Not on Playbay yet](../../guide/services.md); Yields |
| `Dictionary GetPlacePermissions(int placeId)` | [Not on Playbay yet](../../guide/services.md); Yields |
| `bool RevertAsset(int placeId, int versionNumber)` | [Not on Playbay yet](../../guide/services.md); Yields |
| `void SavePlaceAsync()` | [Not on Playbay yet](../../guide/services.md); Yields |
| `bool SetPlacePermissions(int placeId, AccessType accessType, Array inviteList)` | [Not on Playbay yet](../../guide/services.md); Yields |

Inherited members are listed on [Instance](Instance.md).
