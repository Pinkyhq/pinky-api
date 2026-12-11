# InsertService

Inherits: [Instance](Instance.md)

Service · Not creatable

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| AllowClientInsertModels | bool | not scriptable |  |
| AllowInsertFreeModels | bool | read and write | Deprecated; Hidden from completion |

## Functions

| Signature | Notes |
| --- | --- |
| `void ApproveAssetId(int assetId)` | Deprecated |
| `void ApproveAssetVersionId(int assetVersionId)` | Deprecated |
| `Array GetBaseCategories()` | [Not on Playbay yet](../../guide/services.md); Yields; Deprecated: use GetBaseSets |
| `Array GetBaseSets()` | [Not on Playbay yet](../../guide/services.md); Yields |
| `Array GetCollection(int categoryId)` | [Not on Playbay yet](../../guide/services.md); Yields |
| `Array GetFreeDecals(string searchText, int pageNum)` | [Not on Playbay yet](../../guide/services.md); Yields |
| `Array GetFreeModels(string searchText, int pageNum)` | [Not on Playbay yet](../../guide/services.md); Yields |
| `int GetLatestAssetVersionAsync(int assetId)` | [Not on Playbay yet](../../guide/services.md); Yields |
| `Array GetUserCategories(int userId)` | [Not on Playbay yet](../../guide/services.md); Yields; Deprecated: use GetUserSets |
| `Array GetUserSets(int userId)` | [Not on Playbay yet](../../guide/services.md); Yields |
| `void Insert(Instance instance)` | Deprecated |
| `Instance LoadAsset(int assetId)` | [Not on Playbay yet](../../guide/services.md); Yields |
| `Instance LoadAssetVersion(int assetVersionId)` | [Not on Playbay yet](../../guide/services.md); Yields |
| `Instance loadAsset(int assetId)` | [Not on Playbay yet](../../guide/services.md); Yields; Deprecated: use LoadAsset |

## Events

| Signature | Notes |
| --- | --- |
| `event InsertError(string key, string message)` | Not available |
| `event InsertReady(string key, Instance instance)` | Not available |
| `event InsertRequestAsset(string key, int assetId, int userId)` | Not available |
| `event InsertRequestAssetVersion(string key, int assetVersionId, int userId)` | Not available |
| `event InternalDelete(Instance instance)` | Not available |

Inherited members are listed on [Instance](Instance.md).
