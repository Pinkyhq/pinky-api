# Player

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| AccountAge | int | read only |  |
| AutoJumpEnabled | bool | read and write |  |
| CameraMaxZoomDistance | float | read and write |  |
| CameraMinZoomDistance | float | read and write |  |
| CameraMode | CameraMode | read and write |  |
| CanLoadCharacterAppearance | bool | read and write |  |
| Character | Object | read and write |  |
| CharacterAppearance | string | read and write | Deprecated: use CharacterAppearanceId; Hidden from completion |
| CharacterAppearanceId | int | read and write |  |
| DataComplexity | int | read only | Deprecated |
| DataReady | bool | read only | Deprecated |
| DevCameraOcclusionMode | DevCameraOcclusionMode | read and write |  |
| DevComputerCameraMode | DevComputerCameraMovementMode | read and write |  |
| DevComputerMovementMode | DevComputerMovementMode | read and write |  |
| DevEnableMouseLock | bool | read and write |  |
| DevTouchCameraMode | DevTouchCameraMovementMode | read and write |  |
| DevTouchMovementMode | DevTouchMovementMode | read and write |  |
| FollowUserId | int | read only |  |
| HealthDisplayDistance | float | read and write |  |
| MembershipType | MembershipType | read only |  |
| NameDisplayDistance | float | read and write |  |
| Neutral | bool | read and write |  |
| RespawnLocation | Object | read and write |  |
| Team | Object | read and write |  |
| TeamColor | BrickColor | read and write |  |
| UserId | int | read and write |  |
| userId | int | read and write | Deprecated: use UserId |

## Functions

| Signature | Notes |
| --- | --- |
| `void ClearCharacterAppearance()` |  |
| `float DistanceFromCharacter(Vector3 point)` |  |
| `Array GetFriendsOnline(int maxFriends)` | [Not on Playbay yet](../../guide/services.md); Yields |
| `Instance GetMouse()` |  |
| `int GetRankInGroup(int groupId)` | Yields |
| `string GetRoleInGroup(int groupId)` | Yields |
| `bool HasAppearanceLoaded()` |  |
| `bool IsBestFriendsWith(int userId)` | Yields; Deprecated |
| `bool IsFriendsWith(int userId)` | Yields |
| `bool IsInGroup(int groupId)` | Yields |
| `bool IsUserAvailableForExperiment()` | Not available; Deprecated |
| `void Kick(string message = "")` |  |
| `bool LoadBoolean(string key)` | Deprecated |
| `void LoadCharacter()` | Yields |
| `void LoadCharacterAppearance(Instance assetInstance)` |  |
| `Instance LoadInstance(string key)` | Deprecated |
| `double LoadNumber(string key)` | Deprecated |
| `string LoadString(string key)` | Deprecated |
| `void Move(Vector3 walkDirection, bool relativeToCamera)` |  |
| `void SaveBoolean(string key, bool value)` | Deprecated |
| `void SaveInstance(string key, Instance value)` | Deprecated |
| `void SaveNumber(string key, double value)` | Deprecated |
| `void SaveString(string key, string value)` | Deprecated |
| `bool WaitForDataReady()` | Yields; Deprecated |
| `bool isFriendsWith(int userId)` | Yields; Deprecated: use IsFriendsWith |
| `bool loadBoolean(string key)` | Deprecated: use LoadBoolean |
| `Instance loadInstance(string key)` | Deprecated: use LoadInstance |
| `double loadNumber(string key)` | Deprecated: use LoadNumber |
| `string loadString(string key)` | Deprecated: use LoadString |
| `void saveBoolean(string key, bool value)` | Deprecated: use SaveBoolean |
| `void saveInstance(string key, Instance value)` | Deprecated: use SaveInstance |
| `void saveNumber(string key, double value)` | Deprecated: use SaveNumber |
| `void saveString(string key, string value)` | Deprecated: use SaveString |
| `bool waitForDataReady()` | Yields; Deprecated: use WaitForDataReady |

## Events

| Signature | Notes |
| --- | --- |
| `event CharacterAdded(Instance character)` |  |
| `event CharacterAppearanceLoaded(Instance character)` |  |
| `event CharacterRemoving(Instance character)` |  |
| `event Chatted(string message, Instance recipient)` |  |
| `event Idled(double time)` |  |
| `event OnTeleport(TeleportState teleportState, int placeId, string spawnName)` | [Not on Playbay yet](../../guide/services.md) |

Inherited members are listed on [Instance](Instance.md).
