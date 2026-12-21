# MarketplaceService

The service responsible for in-game transactions.

Inherits: [Instance](Instance.md)

Service · Not creatable

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Instance GetDeveloperProductsAsync()` | Requests information about products sold in the game. | [Not on Playbay yet](../../guide/services.md); Yields |
| `Dictionary GetProductInfo(int assetId, InfoType infoType)` | Defaults to `Enum.InfoType.Asset`. A client can request the current place by ID. See [Services](../../guide/services.md) for room lookups. | Yields |
| `bool PlayerOwnsAsset(Instance player, int assetId)` | Returns `false` for guests. For a signed-in player the room cannot complete the ownership lookup. | Yields |
| `void PromptGamePassPurchase(Instance player, int gamePassId)` | Requests a purchase prompt for a pass. The request fails because purchases are unavailable. |  |
| `void PromptProductPurchase(Instance player, int productId, bool equipIfPurchased, CurrencyType currencyType)` | Requests a purchase prompt for a product. The request fails because purchases are unavailable. |  |
| `void PromptPurchase(Instance player, int assetId, bool equipIfPurchased, CurrencyType currencyType)` | Requests a purchase prompt for an asset. The request fails because purchases are unavailable. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event PromptGamePassPurchaseFinished(Instance player, int gamePassId, bool wasPurchased)` | Fires when a purchase prompt for a pass is closed. |  |
| `event PromptProductPurchaseFinished(int userId, int productId, bool isPurchased)` | Fires when a purchase prompt for a developer product is closed. | Deprecated |
| `event PromptPurchaseFinished(Instance player, int assetId, bool isPurchased)` | Reports the result of an asset purchase prompt. |  |

## Callbacks

| Signature | Description | Notes |
| --- | --- | --- |
| `callback ProcessReceipt(Dictionary receiptInfo)` | A callback for product receipts. Purchases are unavailable, so it is never called. |  |

Inherited members are listed on [Instance](Instance.md).
