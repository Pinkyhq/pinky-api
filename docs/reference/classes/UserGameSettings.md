# UserGameSettings

Inherits: [Instance](Instance.md)

Service

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| ComputerCameraMovementMode | ComputerCameraMovementMode | read and write |  |
| ComputerMovementMode | ComputerMovementMode | read and write |  |
| ControlMode | ControlMode | read and write |  |
| GamepadCameraSensitivity | float | read and write |  |
| MasterVolume | float | read and write |  |
| MouseSensitivity | float | read and write |  |
| RotationType | RotationType | read and write |  |
| SavedQualityLevel | SavedQualitySetting | read and write |  |
| TouchCameraMovementMode | TouchCameraMovementMode | read and write |  |
| TouchMovementMode | TouchMovementMode | read and write |  |

## Functions

| Signature | Notes |
| --- | --- |
| `int GetCameraYInvertValue()` |  |
| `bool InFullScreen()` |  |
| `bool InStudioMode()` |  |
| `void SetCameraYInvertVisible()` |  |
| `void SetGamepadCameraSensitivityVisible()` |  |

## Events

| Signature | Notes |
| --- | --- |
| `event FullscreenChanged(bool isFullscreen)` |  |
| `event StudioModeChanged(bool isStudioMode)` | Not built yet |

Inherited members are listed on [Instance](Instance.md).
