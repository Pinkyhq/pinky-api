# VRService

Provides navigation events. The client does not enable headset tracking.

Inherits: [Instance](Instance.md)

Service

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| VREnabled | bool | read only | Returns `false`. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `CoordinateFrame GetUserCFrame(UserCFrame type)` | Returns the last frame for this body part, or `CFrame.new()` if no frame is available. |  |
| `bool GetUserCFrameEnabled(UserCFrame type)` | Returns `false`. |  |
| `void RecenterUserHeadCFrame()` | Returns without moving the view. | Does nothing |
| `void RequestNavigation(CoordinateFrame cframe, UserCFrame inputUserCFrame)` | Fires `NavigationRequested` with the supplied frame and body part. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event NavigationRequested(CoordinateFrame cframe, UserCFrame inputUserCFrame)` | Fires when navigation is requested from `VRService`. |  |
| `event UserCFrameChanged(UserCFrame type, CoordinateFrame value)` | Frame updates go to `UserInputService.UserCFrameChanged`. | Not available |
| `event UserCFrameEnabled(UserCFrame type, bool enabled)` | Fires when a `UserCFrame` is enabled or disabled. | Not available |

Inherited members are listed on [Instance](Instance.md).
