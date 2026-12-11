# TeleportService

Inherits: [Instance](Instance.md)

Service

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| CustomizedTeleportUI | bool | read and write | Deprecated |

## Functions

| Signature | Notes |
| --- | --- |
| `Variant GetLocalPlayerTeleportData()` |  |
| `Tuple GetPlayerPlaceInstanceAsync(int userId)` | [Not on Playbay yet](../../guide/services.md); Yields |
| `Variant GetTeleportSetting(string setting)` |  |
| `string ReserveServer(int placeId)` | [Not on Playbay yet](../../guide/services.md); Yields |
| `void SetTeleportSetting(string setting, Variant value)` |  |
| `void Teleport(int placeId, Instance player, Variant teleportData, Instance customLoadingScreen)` | [Not on Playbay yet](../../guide/services.md) |
| `void TeleportToPlaceInstance(int placeId, string instanceId, Instance player, string spawnName = "", Variant teleportData, Instance customLoadingScreen)` | [Not on Playbay yet](../../guide/services.md) |
| `void TeleportToPrivateServer(int placeId, string reservedServerAccessCode, Objects players, string spawnName = "", Variant teleportData, Instance customLoadingScreen)` | [Not on Playbay yet](../../guide/services.md) |
| `void TeleportToSpawnByName(int placeId, string spawnName, Instance player, Variant teleportData, Instance customLoadingScreen)` | [Not on Playbay yet](../../guide/services.md) |

## Events

| Signature | Notes |
| --- | --- |
| `event LocalPlayerArrivedFromTeleport(Instance loadingGui, Variant dataTable)` | [Not on Playbay yet](../../guide/services.md) |

Inherited members are listed on [Instance](Instance.md).
