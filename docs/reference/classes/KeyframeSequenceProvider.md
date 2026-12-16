# KeyframeSequenceProvider

Provides functions to load and preview `KeyframeSequence`.

Inherits: [Instance](Instance.md)

Service · Not creatable

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Instance GetAnimations(int userId)` | Requests a list of animations owned by the specified user. | [Not on Playbay yet](../../guide/services.md); Yields |
| `Instance GetKeyframeSequence(Content assetId)` | Returns a `KeyframeSequence` from a given asset URL. |  |
| `Instance GetKeyframeSequenceAsync(Content assetId)` | Requests the `KeyframeSequence` for an asset ID. | Not available; Yields |
| `Instance GetKeyframeSequenceById(int assetId, bool useCache)` | Returns the `KeyframeSequence` for an asset ID. |  |
| `Content RegisterActiveKeyframeSequence(Instance keyframeSequence)` | Generates a temporary asset ID from a `KeyframeSequence` that can be used for localized testing of an animation. |  |
| `Content RegisterKeyframeSequence(Instance keyframeSequence)` | Generates a temporary asset ID from a `KeyframeSequence` that can be used for localized testing of an animation. |  |

Inherited members are listed on [Instance](Instance.md).
