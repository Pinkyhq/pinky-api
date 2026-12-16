# Dragger

A helper object used to create tools that can drag parts.

Inherits: [Instance](Instance.md)

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void AxisRotate(Axis axis)` | Rotates the dragged parts 90 degrees around the specified axis. |  |
| `void MouseDown(Instance mousePart, Vector3 pointOnMousePart, Objects parts)` | Initializes a dragging action, specifying which parts to use when dragging. |  |
| `void MouseMove(Ray mouseRay)` | Attempts to move the dragged part to the point where the mouse ray hits another part. |  |
| `void MouseUp()` | Stops the current dragging action (made by `Dragger.MouseDown`). |  |

Inherited members are listed on [Instance](Instance.md).
