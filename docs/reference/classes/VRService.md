# VRService

Inherits: [Instance](Instance.md)

Service

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| VREnabled | bool | read only |  |

## Functions

| Signature | Notes |
| --- | --- |
| `CoordinateFrame GetUserCFrame(UserCFrame type)` |  |
| `bool GetUserCFrameEnabled(UserCFrame type)` |  |
| `void RecenterUserHeadCFrame()` |  |
| `void RequestNavigation(CoordinateFrame cframe, UserCFrame inputUserCFrame)` |  |

## Events

| Signature | Notes |
| --- | --- |
| `event NavigationRequested(CoordinateFrame cframe, UserCFrame inputUserCFrame)` |  |
| `event UserCFrameChanged(UserCFrame type, CoordinateFrame value)` |  |
| `event UserCFrameEnabled(UserCFrame type, bool enabled)` | Not available |

Inherited members are listed on [Instance](Instance.md).
