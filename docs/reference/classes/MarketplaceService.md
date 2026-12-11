# MarketplaceService

Inherits: [Instance](Instance.md)

Service · Not creatable

## Functions

| Signature | Notes |
| --- | --- |
| `Instance GetDeveloperProductsAsync()` | [Not on Playbay yet](../../guide/services.md); Yields |
| `Dictionary GetProductInfo(int assetId, InfoType infoType)` | [Not on Playbay yet](../../guide/services.md); Yields |
| `bool PlayerOwnsAsset(Instance player, int assetId)` | Yields |
| `void PromptGamePassPurchase(Instance player, int gamePassId)` |  |
| `void PromptProductPurchase(Instance player, int productId, bool equipIfPurchased, CurrencyType currencyType)` |  |
| `void PromptPurchase(Instance player, int assetId, bool equipIfPurchased, CurrencyType currencyType)` |  |

## Events

| Signature | Notes |
| --- | --- |
| `event PromptGamePassPurchaseFinished(Instance player, int gamePassId, bool wasPurchased)` |  |
| `event PromptProductPurchaseFinished(int userId, int productId, bool isPurchased)` | Deprecated |
| `event PromptPurchaseFinished(Instance player, int assetId, bool isPurchased)` |  |

## Callbacks

| Signature | Notes |
| --- | --- |
| `callback ProcessReceipt(Dictionary receiptInfo)` |  |

Inherited members are listed on [Instance](Instance.md).
