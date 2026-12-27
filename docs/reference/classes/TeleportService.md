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
| `Variant GetLocalPlayerTeleportData()` | Gets the data the local player's last teleport brought, or `nil`. It comes from the player's computer: never trust it for anything a cheater could gain from. |  |
| `Tuple GetPlayerPlaceInstanceAsync(int userId)` | Finds a player in this server and gives four values: whether they were found, an error text, the place ID and the server's `JobId`. | [Limits](../../guide/teleports.md#limits); Yields |
| `Variant GetTeleportSetting(string setting)` | Retrieves a teleport setting saved using `TeleportService.SetTeleportSetting` using the given key. |  |
| `string ReserveServer(int placeId)` | Reserves a private server of one of your own places and gets the code that `TeleportToPrivateServer` takes. | [Limits](../../guide/teleports.md#limits); Yields |
| `void SetTeleportSetting(string setting, Variant value)` | Stores a value under a given key that persists across all teleportations in the same game. |  |
| `void Teleport(int placeId, Instance player, Variant teleportData, Instance customLoadingScreen)` | Moves a player to a server of the place with the specified ID. | [Limits](../../guide/teleports.md#limits) |
| `void TeleportToPlaceInstance(int placeId, string instanceId, Instance player, string spawnName = "", Variant teleportData, Instance customLoadingScreen)` | Moves a player to one public server of a place, named by its `JobId`. | [Limits](../../guide/teleports.md#limits) |
| `void TeleportToPrivateServer(int placeId, string reservedServerAccessCode, Objects players, string spawnName = "", Variant teleportData, Instance customLoadingScreen)` | Moves players to a reserved server using its access code. Server scripts only. | [Limits](../../guide/teleports.md#limits) |
| `void TeleportToSpawnByName(int placeId, string spawnName, Instance player, Variant teleportData, Instance customLoadingScreen)` | Moves a player to a place, where they appear at the `SpawnLocation` with that name if it is open to them. | [Limits](../../guide/teleports.md#limits) |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event LocalPlayerArrivedFromTeleport(Instance loadingGui, Variant dataTable)` | Fires when the `Players.LocalPlayer` enters the place following a teleport. Connect it in a LocalScript in `ReplicatedFirst`, which runs early enough to hear it. The screen and data arrive only between places of the same creator. |  |

Inherited members are listed on [Instance](Instance.md).
