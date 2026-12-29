# BasePart

The abstract base class for in-world objects that physically interact.

Inherits: [PVInstance](PVInstance.md) › [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Anchored | bool | read and write | Determines whether physics can move the part. |  |
| BackParamA | float | read and write | The first surface parameter for the back face of the part. |  |
| BackParamB | float | read and write | The second surface parameter for the back face of the part. |  |
| BackSurface | SurfaceType | read and write | The surface type for the back face of the part. |  |
| BackSurfaceInput | InputType | read and write | The control input for the back face of the part. |  |
| BottomParamA | float | read and write | The first surface parameter for the bottom face of the part. |  |
| BottomParamB | float | read and write | The second surface parameter for the bottom face of the part. |  |
| BottomSurface | SurfaceType | read and write | The surface type for the bottom face of the part. |  |
| BottomSurfaceInput | InputType | read and write | The control input for the bottom face of the part. |  |
| BrickColor | BrickColor | read and write | The part's color expressed as a named palette color. |  |
| CFrame | CoordinateFrame | read and write | Determines the position and orientation of the `BasePart` in the world. |  |
| CanCollide | bool | read and write | Determines whether a part may collide with other parts. |  |
| CenterOfMass | Vector3 | read only | Describes the local position of a part's center of mass, relative to its `BasePart.CFrame`. | Not available |
| CollisionGroupId | int | read and write | Describes the automatically set ID number of a part's collision group. |  |
| Color | Color3 | read and write | The part's color expressed as a `Color3`. |  |
| CustomPhysicalProperties | PhysicalProperties | read and write | Overrides the material's density, friction, elasticity, and contact weights. |  |
| Elasticity | float | read and write | The elasticity value stored on the part. |  |
| Friction | float | read and write | The friction value stored on the part. |  |
| FrontParamA | float | read and write | The first surface parameter for the front face of the part. |  |
| FrontParamB | float | read and write | The second surface parameter for the front face of the part. |  |
| FrontSurface | SurfaceType | read and write | The surface type for the front face of the part. |  |
| FrontSurfaceInput | InputType | read and write | The control input for the front face of the part. |  |
| LeftParamA | float | read and write | The first surface parameter for the left face of the part. |  |
| LeftParamB | float | read and write | The second surface parameter for the left face of the part. |  |
| LeftSurface | SurfaceType | read and write | The surface type for the left face of the part. |  |
| LeftSurfaceInput | InputType | read and write | The control input for the left face of the part. |  |
| LocalTransparencyModifier | float | read and write | Adjusts the part's transparency for the local player. |  |
| Locked | bool | read and write | Determines whether the part can be selected in the editor. |  |
| Material | Material | read and write | Determines the texture and default physical properties of a part. |  |
| Orientation | Vector3 | read and write | Describes the rotation of the part in the world. |  |
| OrientationLocal | Vector3 | not scriptable | The part's orientation relative to its parent part, or to the world if it has no parent part. |  |
| Position | Vector3 | read and write | Describes the position of the part in the world. |  |
| PositionLocal | Vector3 | not scriptable | The part's position relative to its parent part, or to the world if it has no parent part. |  |
| ReceiveAge | float | read only | Defaults to `0`. It does not track the time since a physics update. |  |
| Reflectance | float | read and write | Determines how much a part reflects the skybox. |  |
| ResizeIncrement | int | read only | The nominal resize step in studs. It is `2` for a `TrussPart` and `1` by default. |  |
| ResizeableFaces | Faces | read only | Defaults to all six faces. |  |
| RightParamA | float | read and write | The first surface parameter for the right face of the part. |  |
| RightParamB | float | read and write | The second surface parameter for the right face of the part. |  |
| RightSurface | SurfaceType | read and write | The surface type for the right face of the part. |  |
| RightSurfaceInput | InputType | read and write | The control input for the right face of the part. |  |
| RotVelocity | Vector3 | read and write | The part's angular velocity in radians per second. |  |
| Rotation | Vector3 | read and write | The rotation of the part in degrees for the three axes. |  |
| Size | Vector3 | read and write | The dimensions of the part along its local X, Y, and Z axes. |  |
| SpecificGravity | float | read only | The density from the part's custom physical properties, or from its material if it has no custom properties. | Deprecated |
| TopParamA | float | read and write | The first surface parameter for the top face of the part. |  |
| TopParamB | float | read and write | The second surface parameter for the top face of the part. |  |
| TopSurface | SurfaceType | read and write | The surface type for the top face of the part. |  |
| TopSurfaceInput | InputType | read and write | The control input for the top face of the part. |  |
| Transparency | float | read and write | Determines how much a part can be seen through (the inverse of part opacity). |  |
| Velocity | Vector3 | read and write | The part's linear velocity in studs per second. |  |
| brickColor | BrickColor | read and write | Another name for `BrickColor`. | Deprecated: use BrickColor |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void BreakJoints()` | Breaks joints connecting the part to neighboring parts. |  |
| `bool CanCollideWith(Instance part)` | Returns whether the parts can collide with each other. |  |
| `Tuple CanSetNetworkOwnership()` | Checks whether you can set a part's network ownership. |  |
| `Objects GetConnectedParts(bool recursive)` | Returns a table of parts connected to the object by any kind of rigid joint. |  |
| `float GetMass()` | Returns the mass of the part. |  |
| `Instance GetNetworkOwner()` | Returns the current player who is the network owner of this part, or `nil` in case of the server. |  |
| `bool GetNetworkOwnershipAuto()` | Returns `true` when the assembly's ownership rule is `Automatic`. |  |
| `CoordinateFrame GetRenderCFrame()` | Returns the part's position and orientation for rendering. | Deprecated |
| `Instance GetRootPart()` | Returns the base part of an assembly of parts. |  |
| `Objects GetTouchingParts()` | Returns the parts touching this part. |  |
| `bool IsGrounded()` | Checks whether the part belongs to an assembly held in place. |  |
| `void MakeJoints()` | Creates joints where matching surfaces of neighboring parts meet. |  |
| `bool Resize(NormalId normalId, int deltaAmount)` | Adds `deltaAmount` studs from the selected face, subject to size limits. A blocked resize restores the previous size and returns `false`. |  |
| `void SetNetworkOwner(Instance playerInstance)` | Sets the given player as network owner for this and all connected parts. |  |
| `void SetNetworkOwnershipAuto()` | Lets the game engine dynamically decide who will handle the part's physics (one of the clients or the server). |  |
| `void breakJoints()` | Another name for `BreakJoints`. | Deprecated: use BreakJoints |
| `float getMass()` | Another name for `GetMass`. | Deprecated |
| `void makeJoints()` | Another name for `MakeJoints`. | Deprecated |
| `bool resize(NormalId normalId, int deltaAmount)` | Another name for `Resize`. | Deprecated: use Resize |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event LocalSimulationTouched(Instance part)` | Fires on the local client when another part comes in contact with this part. | Deprecated |
| `event OutfitChanged()` | Fires when the part's appearance changes due to a `Shirt`. | Deprecated |
| `event StoppedTouching(Instance otherPart)` | Fires on the local client when a part stops touching another part. | Deprecated: use TouchEnded |
| `event TouchEnded(Instance otherPart)` | Fires when a part stops touching another part as a result of physical movement. |  |
| `event Touched(Instance otherPart)` | Fires when a part touches another part as a result of physical movement. |  |
| `event touched(Instance otherPart)` | Another name for `Touched`. | Deprecated: use Touched |

Inherited members are listed on [PVInstance](PVInstance.md), [Instance](Instance.md).
