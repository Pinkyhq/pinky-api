# DataModel

The root of the place's object tree, available as `game`.

Inherits: [ServiceProvider](ServiceProvider.md) › [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| CreatorId | int | read only | Describes the ID of the user or group that owns the place. |  |
| CreatorType | CreatorType | read only | Describes the `CreatorType` of the place, whether the place is owned by a user or a group. |  |
| GearGenreSetting | GearGenreSetting | read only | The setting for restricting gear by genre. |  |
| Genre | Genre | read only | The place's genre. |  |
| JobId | string | read only | The ID of this server, for `TeleportToPlaceInstance`. Empty in editor play tests. |  |
| PlaceId | int | read only | Describes the ID of the place running on the server. |  |
| PlaceVersion | int | read only | Describes the version of the place the server is running on. |  |
| VIPServerId | string | read only | The private server identifier. Defaults to an empty string. |  |
| VIPServerOwnerId | int | read only | The private server owner's player number. Defaults to `0`. |  |
| Workspace | Object | read only | A reference to the `Workspace` service. |  |
| lighting | Object | read only | Refers to the game's `Lighting` service. | Deprecated |
| workspace | Object | read only | Another name for `Workspace`. | Deprecated: use Workspace |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void BindToClose(Function function)` | Binds a function to be called before the server shuts down. |  |
| `string GetMessage()` | Returns an empty string. | Deprecated |
| `bool GetRemoteBuildMode()` | Returns `false`. | Deprecated |
| `bool IsGearTypeAllowed(GearType gearType)` | Returns whether gear of the given `GearType` is permitted to be added to `Player` `StarterGear`. |  |
| `bool IsLoaded()` | Returns true if the client has finished loading the game for the first time. |  |
| `bool SavePlace(SaveFilter saveFilter)` | Requests a save of the current place. | [Not on Playbay yet](../../guide/services.md); Yields; Deprecated |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event AllowedGearTypeChanged()` | Fires when the allowed gear types change. | Deprecated |
| `event GraphicsQualityChangeRequest(bool betterQuality)` | Fires when the player requests higher or lower graphics quality. |  |
| `event ItemChanged(Instance object, Property descriptor)` | Fires when a property of any object in the `DataModel` is changed. | Deprecated |
| `event Loaded()` | Fires on the client when the game finishes loading for the first time. |  |

## Callbacks

| Signature | Description | Notes |
| --- | --- | --- |
| `callback OnClose()` | Invoked before the game is shut down. | Not built yet; Deprecated: use BindToClose |

Inherited members are listed on [ServiceProvider](ServiceProvider.md), [Instance](Instance.md).
