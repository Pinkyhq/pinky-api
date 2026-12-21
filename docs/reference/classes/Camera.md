# Camera

A viewpoint from which the game world is rendered.

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| CFrame | CoordinateFrame | read and write | Sets the position and orientation of the camera. |  |
| CameraSubject | Object | read and write | The `Humanoid` or `BasePart` that is the `Camera` subject. |  |
| CameraType | CameraType | read and write | Specifies the `CameraType` to be read by the camera scripts. |  |
| CoordinateFrame | CoordinateFrame | read and write | Another name for `Camera.CFrame`. | Deprecated: use CFrame |
| FieldOfView | float | read and write | The camera's vertical viewing angle in degrees. |  |
| Focus | CoordinateFrame | read and write | The point in the world that the camera focuses on. |  |
| HeadLocked | bool | read and write | Toggles whether the camera will automatically track the head motion of a player using a VR device. |  |
| HeadScale | float | read and write | Sets the scale of the user's perspective of the world when using VR. |  |
| ViewportSize | Vector2 | read only | The width and height of the camera's viewport in pixels. |  |
| focus | CoordinateFrame | read and write | Another name for `Focus`. | Deprecated: use Focus |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `float GetLargestCutoffDistance(Objects ignoreList)` | Returns how far the camera must move toward its focus to clear the view. |  |
| `float GetPanSpeed()` | Returns the current 'pan' speed of the `Camera`. |  |
| `Objects GetPartsObscuringTarget(Array castPoints, Objects ignoreList)` | Returns the parts blocking the view from the camera to the specified points. |  |
| `CoordinateFrame GetRenderCFrame()` | Returns the camera frame used for rendering, including roll and any tracked head movement. |  |
| `float GetRoll()` | Returns in radians the current roll, or rotation around the camera's Z-axis, applied to the `Camera` using `Camera.SetRoll`. |  |
| `float GetTiltSpeed()` | Returns the current tilt speed of the `Camera`. |  |
| `void Interpolate(CoordinateFrame endPos, CoordinateFrame endFocus, float duration)` | Tweens the `Camera` in a linear fashion toward a `Camera.CFrame` and `Camera.Focus` over a given duration. |  |
| `void PanUnits(int units)` | Pans the `Camera` around the `Camera.Focus` in 45-degree increments around the Y axis. |  |
| `Ray ScreenPointToRay(float x, float y, float depth)` | Returns a unit `Ray` through a screen position in pixels, starting at the specified depth. |  |
| `void SetCameraPanMode(CameraPanMode mode)` | Sets the `CameraPanMode` to be used by the `Camera` on mobile devices. |  |
| `void SetRoll(float rollAngle)` | Sets the current rotation applied around the camera's Z-axis. |  |
| `bool TiltUnits(int units)` | Tilts the `Camera` around its `Camera.Focus` in 10-degree increments around the camera's X axis. |  |
| `Ray ViewportPointToRay(float x, float y, float depth)` | Returns a unit `Ray` through a viewport position in pixels, starting at the specified depth. |  |
| `Tuple WorldToScreenPoint(Vector3 worldPoint)` | Returns the screen location and depth of a `Vector3` `worldPoint` and whether this point is within the bounds of the screen. |  |
| `Tuple WorldToViewportPoint(Vector3 worldPoint)` | Returns the screen location and depth of a `Vector3` `worldPoint` and whether this point is within the bounds of the screen. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event InterpolationFinished()` | Fires when the `Camera` has finished interpolating using `Camera.Interpolate`. |  |

Inherited members are listed on [Instance](Instance.md).
