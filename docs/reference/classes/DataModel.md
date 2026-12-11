# DataModel

Inherits: [ServiceProvider](ServiceProvider.md) › [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| CreatorId | int | read only |  |
| CreatorType | CreatorType | read only |  |
| GearGenreSetting | GearGenreSetting | read only |  |
| Genre | Genre | read only |  |
| JobId | string | read only |  |
| PlaceId | int | read only |  |
| PlaceVersion | int | read only |  |
| VIPServerId | string | read only |  |
| VIPServerOwnerId | int | read only |  |
| Workspace | Object | read only |  |
| lighting | Object | read only | Deprecated |
| workspace | Object | read only | Deprecated: use Workspace |

## Functions

| Signature | Notes |
| --- | --- |
| `void BindToClose(Function function)` |  |
| `string GetMessage()` | Deprecated |
| `bool GetRemoteBuildMode()` | Deprecated |
| `bool IsGearTypeAllowed(GearType gearType)` |  |
| `bool IsLoaded()` |  |
| `bool SavePlace(SaveFilter saveFilter)` | [Not on Playbay yet](../../guide/services.md); Yields; Deprecated |

## Events

| Signature | Notes |
| --- | --- |
| `event AllowedGearTypeChanged()` | Deprecated |
| `event GraphicsQualityChangeRequest(bool betterQuality)` |  |
| `event ItemChanged(Instance object, Property descriptor)` | Deprecated |
| `event Loaded()` |  |

## Callbacks

| Signature | Notes |
| --- | --- |
| `callback OnClose()` | Not built yet; Deprecated: use BindToClose |

Inherited members are listed on [ServiceProvider](ServiceProvider.md), [Instance](Instance.md).
