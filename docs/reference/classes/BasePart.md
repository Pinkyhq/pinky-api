# BasePart

Inherits: [PVInstance](PVInstance.md) › [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| Anchored | bool | read and write |  |
| BackParamA | float | read and write |  |
| BackParamB | float | read and write |  |
| BackSurface | SurfaceType | read and write |  |
| BackSurfaceInput | InputType | read and write |  |
| BottomParamA | float | read and write |  |
| BottomParamB | float | read and write |  |
| BottomSurface | SurfaceType | read and write |  |
| BottomSurfaceInput | InputType | read and write |  |
| BrickColor | BrickColor | read and write |  |
| CFrame | CoordinateFrame | read and write |  |
| CanCollide | bool | read and write |  |
| CenterOfMass | Vector3 | read only | Not available |
| CollisionGroupId | int | read and write |  |
| Color | Color3 | read and write |  |
| CustomPhysicalProperties | PhysicalProperties | read and write |  |
| Elasticity | float | read and write |  |
| Friction | float | read and write |  |
| FrontParamA | float | read and write |  |
| FrontParamB | float | read and write |  |
| FrontSurface | SurfaceType | read and write |  |
| FrontSurfaceInput | InputType | read and write |  |
| LeftParamA | float | read and write |  |
| LeftParamB | float | read and write |  |
| LeftSurface | SurfaceType | read and write |  |
| LeftSurfaceInput | InputType | read and write |  |
| LocalTransparencyModifier | float | read and write |  |
| Locked | bool | read and write |  |
| Material | Material | read and write |  |
| Orientation | Vector3 | read and write |  |
| OrientationLocal | Vector3 | not scriptable |  |
| Position | Vector3 | read and write |  |
| PositionLocal | Vector3 | not scriptable |  |
| ReceiveAge | float | read only |  |
| Reflectance | float | read and write |  |
| ResizeIncrement | int | read only |  |
| ResizeableFaces | Faces | read only |  |
| RightParamA | float | read and write |  |
| RightParamB | float | read and write |  |
| RightSurface | SurfaceType | read and write |  |
| RightSurfaceInput | InputType | read and write |  |
| RotVelocity | Vector3 | read and write |  |
| Rotation | Vector3 | read and write |  |
| Size | Vector3 | read and write |  |
| SpecificGravity | float | read only | Deprecated: use SpecificGravity |
| TopParamA | float | read and write |  |
| TopParamB | float | read and write |  |
| TopSurface | SurfaceType | read and write |  |
| TopSurfaceInput | InputType | read and write |  |
| Transparency | float | read and write |  |
| Velocity | Vector3 | read and write |  |
| brickColor | BrickColor | read and write | Deprecated: use BrickColor |

## Functions

| Signature | Notes |
| --- | --- |
| `void BreakJoints()` |  |
| `bool CanCollideWith(Instance part)` |  |
| `Tuple CanSetNetworkOwnership()` |  |
| `Objects GetConnectedParts(bool recursive)` |  |
| `float GetMass()` |  |
| `Instance GetNetworkOwner()` |  |
| `bool GetNetworkOwnershipAuto()` |  |
| `CoordinateFrame GetRenderCFrame()` | Deprecated |
| `Instance GetRootPart()` |  |
| `Objects GetTouchingParts()` |  |
| `bool IsGrounded()` |  |
| `void MakeJoints()` |  |
| `bool Resize(NormalId normalId, int deltaAmount)` |  |
| `void SetNetworkOwner(Instance playerInstance)` |  |
| `void SetNetworkOwnershipAuto()` |  |
| `void breakJoints()` | Deprecated: use BreakJoints |
| `float getMass()` | Deprecated |
| `void makeJoints()` | Deprecated |
| `bool resize(NormalId normalId, int deltaAmount)` | Deprecated: use Resize |

## Events

| Signature | Notes |
| --- | --- |
| `event LocalSimulationTouched(Instance part)` | Deprecated |
| `event OutfitChanged()` | Deprecated |
| `event StoppedTouching(Instance otherPart)` | Deprecated: use TouchEnded |
| `event TouchEnded(Instance otherPart)` |  |
| `event Touched(Instance otherPart)` |  |
| `event touched(Instance otherPart)` | Deprecated: use Touched |

Inherited members are listed on [PVInstance](PVInstance.md), [Instance](Instance.md).
