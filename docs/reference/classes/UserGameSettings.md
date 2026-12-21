# UserGameSettings

`UserGameSettings` is a singleton class found inside of the `UserSettings` singleton.

Inherits: [Instance](Instance.md)

Service

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| ComputerCameraMovementMode | ComputerCameraMovementMode | read only | The player's camera movement mode on a computer. |  |
| ComputerMovementMode | ComputerMovementMode | read only | The type of controls being used by the client on desktop. |  |
| ControlMode | ControlMode | read only | The player's mouse lock setting. |  |
| GamepadCameraSensitivity | float | read only | Game scripts always read `1`. |  |
| MasterVolume | float | read only | A float between 0 and 1 representing the volume of the game's client. |  |
| MouseSensitivity | float | read only | The sensitivity of the camera to mouse movement. |  |
| RotationType | RotationType | read and write | Controls how the client's character is rotated. |  |
| SavedQualityLevel | SavedQualitySetting | read only | The graphics quality level set by the client. |  |
| TouchCameraMovementMode | TouchCameraMovementMode | read only | The camera type in-use by the client while on a mobile device. |  |
| TouchMovementMode | TouchMovementMode | read only | The type of controls being used by the client on a mobile device. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `int GetCameraYInvertValue()` | Returns `-1` for inverted vertical camera movement and `1` otherwise. |  |
| `bool InFullScreen()` | Returns whether the game window fills the screen. |  |
| `bool InStudioMode()` | Whether the session is running in the editor. |  |
| `void SetCameraYInvertVisible()` | Controls whether the menu shows the option to invert vertical camera movement. |  |
| `void SetGamepadCameraSensitivityVisible()` | Controls whether the menu shows the gamepad camera sensitivity option. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event FullscreenChanged(bool isFullscreen)` | Fires if the user's full screen mode is changed. |  |
| `event StudioModeChanged(bool isStudioMode)` | Fires when the client switches between editing and playing. | Not built yet |

Inherited members are listed on [Instance](Instance.md).
