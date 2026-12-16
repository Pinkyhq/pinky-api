# ContentProvider

Loads assets for the game.

Inherits: [Instance](Instance.md)

Service

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| BaseUrl | string | read only | The base address for content requests. |  |
| RequestQueueSize | int | read only | The number of content requests waiting to finish. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void Preload(Content contentId)` | Queues an asset to be downloaded by the `ContentProvider`. |  |
| `void PreloadAsync(Array contentIdList)` | Waits for the requested assets to finish loading or fail. | Yields |

Inherited members are listed on [Instance](Instance.md).
