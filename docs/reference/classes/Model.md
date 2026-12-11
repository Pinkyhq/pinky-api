# Model

Inherits: [PVInstance](PVInstance.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| PrimaryPart | Object | read and write |  |

## Functions

| Signature | Notes |
| --- | --- |
| `void BreakJoints()` |  |
| `Vector3 GetExtentsSize()` |  |
| `CoordinateFrame GetModelCFrame()` | Deprecated: use GetPrimaryPartCFrame |
| `Vector3 GetModelSize()` | Deprecated: use GetExtentsSize |
| `CoordinateFrame GetPrimaryPartCFrame()` |  |
| `void MakeJoints()` |  |
| `void MoveTo(Vector3 position)` |  |
| `void ResetOrientationToIdentity()` | Deprecated: use SetPrimaryPartCFrame |
| `void SetIdentityOrientation()` | Deprecated: use SetPrimaryPartCFrame |
| `void SetPrimaryPartCFrame(CoordinateFrame cframe)` |  |
| `void TranslateBy(Vector3 delta)` |  |
| `void breakJoints()` | Deprecated: use BreakJoints |
| `void makeJoints()` | Deprecated: use MakeJoints |
| `void move(Vector3 location)` | Deprecated: use MoveTo |
| `void moveTo(Vector3 location)` | Deprecated: use MoveTo |

Inherited members are listed on [PVInstance](PVInstance.md), [Instance](Instance.md).
