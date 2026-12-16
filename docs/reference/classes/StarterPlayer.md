# StarterPlayer

A service which allows the defaults of properties in the `Player` object to be set.

Inherits: [Instance](Instance.md)

Service · Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AllowCustomAnimations | bool | read and write | The setting for custom avatar animations. Assignments leave it unchanged. |  |
| AutoJumpEnabled | bool | read and write | Sets whether the character will automatically jump when hitting an obstacle on a mobile device. |  |
| CameraMaxZoomDistance | float | read and write | The maximum distance the player's default camera is allowed to zoom out in studs. |  |
| CameraMinZoomDistance | float | read and write | The minimum distance in studs the player's default camera is allowed to zoom in. |  |
| CameraMode | CameraMode | read and write | Changes the default camera's mode to either first or third person. |  |
| DevCameraOcclusionMode | DevCameraOcclusionMode | read and write | Sets how the default camera handles objects between the camera and the player. |  |
| DevComputerCameraMovementMode | DevComputerCameraMovementMode | read and write | Lets you overwrite the player's camera mode on a computer. |  |
| DevComputerMovementMode | DevComputerMovementMode | read and write | Lets you overwrite the player's movement mode on a computer. |  |
| DevTouchCameraMovementMode | DevTouchCameraMovementMode | read and write | Lets you overwrite the player's camera mode on a touch-enabled device. |  |
| DevTouchMovementMode | DevTouchMovementMode | read and write | Lets you overwrite the player's movement mode on a touch-enabled device. |  |
| EnableMouseLockOption | bool | read and write | Determines if a player can toggle mouse lock by default. |  |
| HealthDisplayDistance | float | read and write | Sets the distance at which this player will see other `Humanoid` health bars. |  |
| LoadCharacterAppearance | bool | read and write | Whether or not the appearance of a player's character should be loaded. |  |
| NameDisplayDistance | float | read and write | Sets the distance at which this player will see other `Humanoid` names. |  |

Inherited members are listed on [Instance](Instance.md).
