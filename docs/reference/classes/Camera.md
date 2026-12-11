# Camera

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| CFrame | CoordinateFrame | read and write |  |
| CameraSubject | Object | read and write |  |
| CameraType | CameraType | read and write |  |
| CoordinateFrame | CoordinateFrame | read and write | Deprecated: use CFrame |
| FieldOfView | float | read and write |  |
| Focus | CoordinateFrame | read and write |  |
| HeadLocked | bool | read and write |  |
| HeadScale | float | read and write |  |
| ViewportSize | Vector2 | read only |  |
| focus | CoordinateFrame | read and write | Deprecated: use Focus |

## Functions

| Signature | Notes |
| --- | --- |
| `float GetLargestCutoffDistance(Objects ignoreList)` |  |
| `float GetPanSpeed()` |  |
| `Objects GetPartsObscuringTarget(Array castPoints, Objects ignoreList)` |  |
| `CoordinateFrame GetRenderCFrame()` |  |
| `float GetRoll()` |  |
| `float GetTiltSpeed()` |  |
| `void Interpolate(CoordinateFrame endPos, CoordinateFrame endFocus, float duration)` |  |
| `void PanUnits(int units)` |  |
| `Ray ScreenPointToRay(float x, float y, float depth)` |  |
| `void SetCameraPanMode(CameraPanMode mode)` |  |
| `void SetRoll(float rollAngle)` |  |
| `bool TiltUnits(int units)` |  |
| `Ray ViewportPointToRay(float x, float y, float depth)` |  |
| `Tuple WorldToScreenPoint(Vector3 worldPoint)` |  |
| `Tuple WorldToViewportPoint(Vector3 worldPoint)` |  |

## Events

| Signature | Notes |
| --- | --- |
| `event InterpolationFinished()` |  |

Inherited members are listed on [Instance](Instance.md).
