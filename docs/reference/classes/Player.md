# Player

Represents one player connected to the game.

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AccountAge | int | read only | Describes the player's account age in days. |  |
| AutoJumpEnabled | bool | read and write | Determines whether the character of a player using a mobile device will automatically jump upon hitting an obstacle. |  |
| CameraMaxZoomDistance | float | read and write | The maximum distance the player's camera is allowed to zoom out. |  |
| CameraMinZoomDistance | float | read and write | The minimum distance the player's camera is allowed to zoom in. |  |
| CameraMode | CameraMode | read and write | Changes the camera's mode to either first or third person. |  |
| CanLoadCharacterAppearance | bool | read and write | Determines whether the character's appearance will be loaded when the player spawns. |  |
| Character | Object | read and write | A `Model` controlled by the player that contains a `Humanoid`, body parts, scripts, and other objects. |  |
| CharacterAppearance | string | read and write | The URL of the asset containing the character's appearance, clothing, and gear. | Deprecated: use CharacterAppearanceId; Hidden from completion |
| CharacterAppearanceId | int | read and write | Determines the user ID of the account whose character appearance is used for a player's `Player.Character`. |  |
| DataComplexity | int | read only | The amount of data in the player's cache for this place. | Deprecated |
| DataReady | bool | read only | Indicates when the player's data is available to load. | Deprecated |
| DevCameraOcclusionMode | DevCameraOcclusionMode | read and write | Sets how the default camera handles objects between the camera and the player. |  |
| DevComputerCameraMode | DevComputerCameraMovementMode | read and write | Determines player's camera movement mode when using a device with a mouse and keyboard. |  |
| DevComputerMovementMode | DevComputerMovementMode | read and write | Determines player's character movement mode when using a device with a mouse and keyboard. |  |
| DevEnableMouseLock | bool | read and write | Determines if the player can toggle mouse lock. |  |
| DevTouchCameraMode | DevTouchCameraMovementMode | read and write | Determines player's camera movement mode when using a touch-enabled device. |  |
| DevTouchMovementMode | DevTouchMovementMode | read and write | Determines player's character movement mode when using a touch-enabled device. |  |
| FollowUserId | int | read only | The user ID of the person this player followed into the game. |  |
| HealthDisplayDistance | float | read and write | Sets the distance at which this player will see other players' health bars. |  |
| MembershipType | MembershipType | read only | Describes the account's membership type. |  |
| NameDisplayDistance | float | read and write | Sets the distance at which this player will see other players' names. |  |
| Neutral | bool | read and write | Determines whether the player is on a specific team. |  |
| RespawnLocation | Object | read and write | If set, the player will respawn at the given `SpawnLocation`. |  |
| Team | Object | read and write | Determines the `Team` with which the player is associated. |  |
| TeamColor | BrickColor | read and write | Determines the `Team` with which the player is associated with according to that team's `Team.TeamColor`. |  |
| UserId | int | read and write | The player's numeric identifier, negative for guests. |  |
| userId | int | read and write | Another name for `UserId`. | Deprecated: use UserId |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void ClearCharacterAppearance()` | Removes all accessories and other character appearance objects from a player's `Player.Character`. |  |
| `float DistanceFromCharacter(Vector3 point)` | Returns the distance in studs from the character to the supplied position. |  |
| `Array GetFriendsOnline(int maxFriends)` | Requests the player's online friends. | [Not on Playbay yet](../../guide/services.md); Yields |
| `Instance GetMouse()` | Returns the mouse being used by the client. |  |
| `int GetRankInGroup(int groupId)` | Requests the player's group rank and returns zero. | Yields |
| `string GetRoleInGroup(int groupId)` | Requests the player's group role and returns the guest role. | Yields |
| `bool HasAppearanceLoaded()` | Returns whether or not the appearance of the player's character has loaded. |  |
| `bool IsBestFriendsWith(int userId)` | Checks for a best friend relationship and returns `false`. | Yields; Deprecated |
| `bool IsFriendsWith(int userId)` | Checks whether two signed-in players in this room are friends. | Yields |
| `bool IsInGroup(int groupId)` | Checks for group membership and returns `false`. | Yields |
| `bool IsUserAvailableForExperiment()` | Checks whether the player is eligible for an experiment. | Not available; Deprecated |
| `void Kick(string message = "")` | Forcibly disconnect a player from the game, optionally providing a message. |  |
| `bool LoadBoolean(string key)` | Retrieves the Boolean saved under the supplied key. | Deprecated |
| `void LoadCharacter()` | Replaces the player's character with a freshly spawned character. | Yields |
| `void LoadCharacterAppearance(Instance assetInstance)` | Places the given instance either in the player's character, head, or `StarterGear` based on the instance's class. |  |
| `Instance LoadInstance(string key)` | Retrieves the instance saved under the supplied key. | Deprecated |
| `double LoadNumber(string key)` | Retrieves the number saved under the supplied key. | Deprecated |
| `string LoadString(string key)` | Retrieves the string saved under the supplied key. | Deprecated |
| `void Move(Vector3 walkDirection, bool relativeToCamera)` | Causes the player's character to walk in the given direction until stopped, or interrupted by the player (by using their controls). |  |
| `void SaveBoolean(string key, bool value)` | Stores a Boolean under the supplied key for retrieval with `LoadBoolean`. | Deprecated |
| `void SaveInstance(string key, Instance value)` | Stores an instance under the supplied key for retrieval with `LoadInstance`. | Deprecated |
| `void SaveNumber(string key, double value)` | Stores a number under the supplied key for retrieval with `LoadNumber`. | Deprecated |
| `void SaveString(string key, string value)` | Stores a string under the supplied key for retrieval with `LoadString`. | Deprecated |
| `bool WaitForDataReady()` | Waits for the player's saved data to become available. | Yields; Deprecated |
| `bool isFriendsWith(int userId)` | Another name for `IsFriendsWith`. | Yields; Deprecated: use IsFriendsWith |
| `bool loadBoolean(string key)` | Another name for `LoadBoolean`. | Deprecated: use LoadBoolean |
| `Instance loadInstance(string key)` | Another name for `LoadInstance`. | Deprecated: use LoadInstance |
| `double loadNumber(string key)` | Another name for `LoadNumber`. | Deprecated: use LoadNumber |
| `string loadString(string key)` | Another name for `LoadString`. | Deprecated: use LoadString |
| `void saveBoolean(string key, bool value)` | Another name for `SaveBoolean`. | Deprecated: use SaveBoolean |
| `void saveInstance(string key, Instance value)` | Another name for `SaveInstance`. | Deprecated: use SaveInstance |
| `void saveNumber(string key, double value)` | Another name for `SaveNumber`. | Deprecated: use SaveNumber |
| `void saveString(string key, string value)` | Another name for `SaveString`. | Deprecated: use SaveString |
| `bool waitForDataReady()` | Another name for `WaitForDataReady`. | Yields; Deprecated: use WaitForDataReady |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event CharacterAdded(Instance character)` | Fires when a player's character spawns or respawns. |  |
| `event CharacterAppearanceLoaded(Instance character)` | Fires when the full appearance of a `Player.Character` has been inserted. |  |
| `event CharacterRemoving(Instance character)` | Fires right before a player's character is removed. |  |
| `event Chatted(string message, Instance recipient)` | Fires when the player sends a chat message. |  |
| `event Idled(double time)` | This event fires approximately two minutes after the engine classifies the player as idle. |  |
| `event OnTeleport(TeleportState teleportState, int placeId, string spawnName)` | Fires when the teleport state of a player changes. | [Not on Playbay yet](../../guide/services.md) |

Inherited members are listed on [Instance](Instance.md).
