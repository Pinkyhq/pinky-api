# TeleportService

Handles requests to move players between places and servers.

Inherits: [Instance](Instance.md)

Service

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| CustomizedTeleportUI | bool | read and write | The setting for a custom interface during a teleport. | Deprecated |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Variant GetLocalPlayerTeleportData()` | Queries the local player's arrival data and returns `nil`. |  |
| `Tuple GetPlayerPlaceInstanceAsync(int userId)` | Requests information about the place and server the specified player has joined. | [Not on Playbay yet](../../guide/services.md); Yields |
| `Variant GetTeleportSetting(string setting)` | Retrieves a teleport setting saved using `TeleportService.SetTeleportSetting` using the given key. |  |
| `string ReserveServer(int placeId)` | Requests an access code for a reserved server in the specified place. | [Not on Playbay yet](../../guide/services.md); Yields |
| `void SetTeleportSetting(string setting, Variant value)` | Stores a value under a given key that persists across all teleportations in the same game. |  |
| `void Teleport(int placeId, Instance player, Variant teleportData, Instance customLoadingScreen)` | Requests a transfer to the place with the specified ID. | [Not on Playbay yet](../../guide/services.md) |
| `void TeleportToPlaceInstance(int placeId, string instanceId, Instance player, string spawnName = "", Variant teleportData, Instance customLoadingScreen)` | Requests a transfer to a particular server of a place. | [Not on Playbay yet](../../guide/services.md) |
| `void TeleportToPrivateServer(int placeId, string reservedServerAccessCode, Objects players, string spawnName = "", Variant teleportData, Instance customLoadingScreen)` | Requests a transfer of the specified players to a reserved server using its access code. | [Not on Playbay yet](../../guide/services.md) |
| `void TeleportToSpawnByName(int placeId, string spawnName, Instance player, Variant teleportData, Instance customLoadingScreen)` | Requests a transfer to a named `SpawnLocation` in the destination place. | [Not on Playbay yet](../../guide/services.md) |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event LocalPlayerArrivedFromTeleport(Instance loadingGui, Variant dataTable)` | Fires when the `Players.LocalPlayer` enters the place following a teleport. | [Not on Playbay yet](../../guide/services.md) |

Inherited members are listed on [Instance](Instance.md).
