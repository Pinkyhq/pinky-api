# InsertService

Provides functions for loading and inserting assets.

Inherits: [Instance](Instance.md)

Service · Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AllowClientInsertModels | bool | not scriptable | The setting for whether clients may insert models. |  |
| AllowInsertFreeModels | bool | read and write | Whether free models may be inserted into the game. | Deprecated; Hidden from completion |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void ApproveAssetId(int assetId)` | Accepts an asset ID without changing its approval. | Deprecated |
| `void ApproveAssetVersionId(int assetVersionId)` | Accepts an asset version ID without changing its approval. | Deprecated |
| `Array GetBaseCategories()` | Another name for `GetBaseSets`. | [Not on Playbay yet](../../guide/services.md); Yields; Deprecated: use GetBaseSets |
| `Array GetBaseSets()` | Requests a list of the available base sets. | [Not on Playbay yet](../../guide/services.md); Yields |
| `Array GetCollection(int categoryId)` | Requests the models in a category. | [Not on Playbay yet](../../guide/services.md); Yields |
| `Array GetFreeDecals(string searchText, int pageNum)` | Requests a list of free decals. | [Not on Playbay yet](../../guide/services.md); Yields |
| `Array GetFreeModels(string searchText, int pageNum)` | Requests a list of free models. | [Not on Playbay yet](../../guide/services.md); Yields |
| `int GetLatestAssetVersionAsync(int assetId)` | Requests the ID of the most recent version of an asset. | [Not on Playbay yet](../../guide/services.md); Yields |
| `Array GetUserCategories(int userId)` | Another name for `GetUserSets`. | [Not on Playbay yet](../../guide/services.md); Yields; Deprecated: use GetUserSets |
| `Array GetUserSets(int userId)` | Requests a list of sets owned by the user. | [Not on Playbay yet](../../guide/services.md); Yields |
| `void Insert(Instance instance)` | Inserts `Instance` into `Workspace`. | Deprecated |
| `Instance LoadAsset(int assetId)` | Requests a `Model` by number. The room can load only models it ships with. | [Not on Playbay yet](../../guide/services.md); Yields |
| `Instance LoadAssetVersion(int assetVersionId)` | Requests a model containing the specified asset version. | [Not on Playbay yet](../../guide/services.md); Yields |
| `Instance loadAsset(int assetId)` | Another name for `LoadAsset`. | [Not on Playbay yet](../../guide/services.md); Yields; Deprecated: use LoadAsset |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event InsertError(string key, string message)` | Reports the request key and an error message for a failed insertion. | Not available |
| `event InsertReady(string key, Instance instance)` | Reports the request key and the object ready for insertion. | Not available |
| `event InsertRequestAsset(string key, int assetId, int userId)` | Requests insertion of an asset by ID. | Not available |
| `event InsertRequestAssetVersion(string key, int assetVersionId, int userId)` | Requests insertion of a specific asset version. | Not available |
| `event InternalDelete(Instance instance)` | Requests removal of the specified object. | Not available |

Inherited members are listed on [Instance](Instance.md).
