# Attachment

Defines a point and orientation relative to its parent part.

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Axis | Vector3 | read and write | Direction of the X axis of the attachment, represented as a unit `Vector3`. |  |
| CFrame | CoordinateFrame | read and write | `CFrame` offset of the attachment. |  |
| Orientation | Vector3 | read and write | Orientation of the attachment relative to the orientation of its parent. |  |
| Position | Vector3 | read and write | Positional offset of the attachment, relative to the position and orientation of its parent. |  |
| Rotation | Vector3 | read and write | Rotation of the attachment relative to the rotation of its parent. |  |
| SecondaryAxis | Vector3 | read and write | Direction of the Y axis of the attachment, represented as a unit `Vector3`. |  |
| Visible | bool | read and write | Toggles the in-game visibility of the attachment. |  |
| WorldAxis | Vector3 | read only | Direction of the X axis of the attachment relative to the world, represented as a unit `Vector3` with a length of 1. |  |
| WorldOrientation | Vector3 | read only | The attachment's orientation in world coordinates. |  |
| WorldPosition | Vector3 | read only | The attachment's position in world coordinates. |  |
| WorldRotation | Vector3 | read only | The attachment's rotation in world coordinates. | Deprecated |
| WorldSecondaryAxis | Vector3 | read only | Direction of the Y axis of the attachment relative to the world, represented as a unit `Vector3` with a length of 1. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Vector3 GetAxis()` | Returns the value of the attachment's `Attachment.Axis`. |  |
| `Vector3 GetSecondaryAxis()` | Returns the value of the attachment's `Attachment.SecondaryAxis`. |  |
| `void SetAxis(Vector3 axis)` | Sets the value of the attachment's `Attachment.Axis`. |  |
| `void SetSecondaryAxis(Vector3 axis)` | Sets the value of the attachment's `Attachment.SecondaryAxis`. |  |

Inherited members are listed on [Instance](Instance.md).
