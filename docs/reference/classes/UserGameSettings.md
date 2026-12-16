# UserGameSettings

`UserGameSettings` is a singleton class found inside of the `UserSettings` singleton.

Inherits: [Instance](Instance.md)

Service

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| ComputerCameraMovementMode | ComputerCameraMovementMode | read and write | The player's camera movement mode on a computer. |  |
| ComputerMovementMode | ComputerMovementMode | read and write | The type of controls being used by the client on desktop. |  |
| ControlMode | ControlMode | read and write | Toggles whether or not the client can use the `Mouse` Lock Switch mode. |  |
| GamepadCameraSensitivity | float | read and write | Describes how sensitive the camera is when using a gamepad. |  |
| MasterVolume | float | read and write | A float between 0 and 1 representing the volume of the game's client. |  |
| MouseSensitivity | float | read and write | The sensitivity of the camera to mouse movement. |  |
| RotationType | RotationType | read and write | Controls how the client's character is rotated. |  |
| SavedQualityLevel | SavedQualitySetting | read and write | The graphics quality level set by the client. |  |
| TouchCameraMovementMode | TouchCameraMovementMode | read and write | The camera type in-use by the client while on a mobile device. |  |
| TouchMovementMode | TouchMovementMode | read and write | The type of controls being used by the client on a mobile device. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `int GetCameraYInvertValue()` | Returns the camera's Y-invert value. |  |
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
