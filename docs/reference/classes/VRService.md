# VRService

Provides access to virtual reality input and tracking.

Inherits: [Instance](Instance.md)

Service

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| VREnabled | bool | read only | Describes whether the user is using a virtual reality device. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `CoordinateFrame GetUserCFrame(UserCFrame type)` | Returns the position and orientation of the specified tracked body part. |  |
| `bool GetUserCFrameEnabled(UserCFrame type)` | Returns true if the specified `UserCFrame` is available to be listened to. |  |
| `void RecenterUserHeadCFrame()` | Re-centers the `CFrame` to the current location of the VR headset being worn by the user. |  |
| `void RequestNavigation(CoordinateFrame cframe, UserCFrame inputUserCFrame)` | Requests navigation to the specified `CFrame` using the specified `UserCFrame` as the origin for the visualizer parabola. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event NavigationRequested(CoordinateFrame cframe, UserCFrame inputUserCFrame)` | Fires when navigation is requested from `VRService`. |  |
| `event UserCFrameChanged(UserCFrame type, CoordinateFrame value)` | Fires when a `UserCFrame` is changed. |  |
| `event UserCFrameEnabled(UserCFrame type, bool enabled)` | Fires when a `UserCFrame` is enabled or disabled. | Not available |

Inherited members are listed on [Instance](Instance.md).
