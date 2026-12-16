# Model

Groups related objects so their parts can be moved together.

Inherits: [PVInstance](PVInstance.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| PrimaryPart | Object | read and write | The primary part of the `Model`, or `nil` if not explicitly set. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void BreakJoints()` | Breaks joints connecting the model's parts. |  |
| `Vector3 GetExtentsSize()` | Returns the dimensions of the bounding box enclosing the model's parts. |  |
| `CoordinateFrame GetModelCFrame()` | Returns the `CFrame` centered on the model's bounding box. | Deprecated: use GetPrimaryPartCFrame |
| `Vector3 GetModelSize()` | Returns the dimensions of the model's bounding box. | Deprecated: use GetExtentsSize |
| `CoordinateFrame GetPrimaryPartCFrame()` | Returns the `CFrame` of the model's `Model.PrimaryPart`. |  |
| `void MakeJoints()` | Creates joints between compatible surfaces of the model's parts and their neighbors. |  |
| `void MoveTo(Vector3 position)` | Moves the model toward the requested position as a unit. |  |
| `void ResetOrientationToIdentity()` | Returns the model to the rotation recorded as its identity orientation. | Deprecated: use SetPrimaryPartCFrame |
| `void SetIdentityOrientation()` | Records the model's rotation as its identity orientation. | Deprecated: use SetPrimaryPartCFrame |
| `void SetPrimaryPartCFrame(CoordinateFrame cframe)` | Sets the `BasePart.CFrame` of the model's `Model.PrimaryPart`. |  |
| `void TranslateBy(Vector3 delta)` | Shifts a `Model` by the given `Vector3` offset, preserving the model's orientation. |  |
| `void breakJoints()` | Another name for `BreakJoints`. | Deprecated: use BreakJoints |
| `void makeJoints()` | Another name for `MakeJoints`. | Deprecated: use MakeJoints |
| `void move(Vector3 location)` | Another name for `MoveTo`. | Deprecated: use MoveTo |
| `void moveTo(Vector3 location)` | Another name for `MoveTo`. | Deprecated: use MoveTo |

Inherited members are listed on [PVInstance](PVInstance.md), [Instance](Instance.md).
