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
| `Variant GetLocalPlayerTeleportData()` | Returns the arrival data or `nil`. A later local teleport call can replace it even if no new trip starts or the trip fails. Never trust this data on the server. The player can change it. |  |
| `Tuple GetPlayerPlaceInstanceAsync(int userId)` | Server only. For a player in this server, returns `true`, `""`, the place ID and `game.JobId`. Otherwise the call raises an error. Use `pcall` if the player may have left. | [Limits](../../guide/teleports.md#limits); Yields |
| `Variant GetTeleportSetting(string setting)` | Returns the value saved on this client or server with `SetTeleportSetting`, or `nil` if the key has no value. |  |
| `string ReserveServer(int placeId)` | Reserves a private server of one of your own places and gets the code that `TeleportToPrivateServer` takes. | [Limits](../../guide/teleports.md#limits); Yields |
| `void SetTeleportSetting(string setting, Variant value)` | Stores a value only on this client or server. To send it with the player, include it in `teleportData`. |  |
| `void Teleport(int placeId, Instance player, Variant teleportData, Instance customLoadingScreen)` | Moves a player to a server of the place with the specified ID. | [Limits](../../guide/teleports.md#limits) |
| `void TeleportToPlaceInstance(int placeId, string instanceId, Instance player, string spawnName = "", Variant teleportData, Instance customLoadingScreen)` | Moves a player to one public server of a place, named by its `JobId`. | [Limits](../../guide/teleports.md#limits) |
| `void TeleportToPrivateServer(int placeId, string reservedServerAccessCode, Objects players, string spawnName = "", Variant teleportData, Instance customLoadingScreen)` | Moves players to a reserved server using its access code. Server scripts only. | [Limits](../../guide/teleports.md#limits) |
| `void TeleportToSpawnByName(int placeId, string spawnName, Instance player, Variant teleportData, Instance customLoadingScreen)` | Moves a player to a place, where they appear at the `SpawnLocation` with that name if it is open to them. | [Limits](../../guide/teleports.md#limits) |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event LocalPlayerArrivedFromTeleport(Instance loadingGui, Variant dataTable)` | Fires when the `Players.LocalPlayer` enters the place following a teleport. Connect it in a LocalScript in `ReplicatedFirst`, which runs early enough to hear it. The screen and data arrive only between places of the same creator. |  |

Inherited members are listed on [Instance](Instance.md).
