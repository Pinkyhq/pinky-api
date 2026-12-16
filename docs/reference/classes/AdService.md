# AdService

Handles requests to display video advertisements.

Inherits: [Instance](Instance.md)

Service · Not creatable

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void ShowVideoAd()` | Requests a video advertisement. If the device lacks touch input, `VideoAdClosed` reports `false`. | Deprecated |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event VideoAdClosed(bool adShown)` | Reports the result of a video advertisement request. | Deprecated |

Inherited members are listed on [Instance](Instance.md).
