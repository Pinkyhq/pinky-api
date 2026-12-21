# Humanoid

A character controller that manages movement, health, and character states.

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AutoJumpEnabled | bool | read and write | Sets whether the character will automatically jump when they hit an obstacle as a player on a mobile device. |  |
| AutoRotate | bool | read and write | Whether the character turns to face its direction of travel. |  |
| CameraOffset | Vector3 | read and write | Offsets the camera's subject position when it follows this character. |  |
| DisplayDistanceType | HumanoidDisplayDistanceType | read and write | Controls the distance behavior of the humanoid's name and health display. |  |
| Health | float | read and write | Assigning this property clamps the value to the range from zero to `MaxHealth`. `TakeDamage` subtracts its amount without clamping. |  |
| HealthDisplayDistance | float | read and write | Used in conjunction with the `Humanoid.DisplayDistanceType` property to control the distance from which a humanoid's health bar can be seen. |  |
| HealthDisplayType | HumanoidHealthDisplayType | read and write | Controls when the health bar appears. |  |
| HipHeight | float | read and write | Determines the distance off the ground the `Humanoid.RootPart` should be. |  |
| Jump | bool | read and write | If `true`, the `Humanoid` jumps with an upwards force. |  |
| JumpPower | float | read and write | Determines how much upwards force is applied to the `Humanoid` when jumping. |  |
| LeftLeg | Object | read and write | The character's left leg part. Assignments leave this reference unchanged. | Deprecated |
| MaxHealth | float | read and write | Upper limit for direct assignments to `Health`. Lowering it leaves the current health unchanged. |  |
| MaxSlopeAngle | float | read and write | The maximum slope angle that a humanoid can walk on without slipping. |  |
| MoveDirection | Vector3 | read only | Describes the direction that the `Humanoid` is walking in. |  |
| NameDisplayDistance | float | read and write | Used in conjunction with the `Humanoid.DisplayDistanceType` property to control the distance from which a humanoid's name can be seen. |  |
| NameOcclusion | NameOcclusion | read and write | Controls whether a humanoid's name and health bar can be seen behind walls or other objects. |  |
| PlatformStand | bool | read and write | Determines whether the `Humanoid` is in the `HumanoidStateType.PlatformStanding` state. |  |
| RigType | HumanoidRigType | read and write | Identifies the arrangement of the character's body parts. |  |
| RightLeg | Object | read and write | The character's right leg part. Assignments leave this reference unchanged. | Deprecated |
| RootPart | Object | read only | The part at the root of the character's assembly. |  |
| SeatPart | Object | read only | A reference to the seat that a `Humanoid` is sitting in, if any. |  |
| Sit | bool | read and write | Describes whether the `Humanoid` is sitting. |  |
| TargetPoint | Vector3 | read and write | Describes the 3D position where the `Player` controlling the `Humanoid` last clicked in the world while using a `Tool`. |  |
| Torso | Object | read and write | The same root part returned by `RootPart`. Assignments leave the reference unchanged. | Deprecated |
| WalkSpeed | float | read and write | Describes the humanoid's maximum movement speed in studs per second. |  |
| WalkToPart | Object | read and write | A reference to a part whose position is trying to be reached by a humanoid. |  |
| WalkToPoint | Vector3 | read and write | The position that a humanoid is trying to reach, after a call to `Humanoid.MoveTo` is made. |  |
| maxHealth | float | read and write | Another name for `MaxHealth`. | Deprecated: use MaxHealth |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void AddAccessory(Instance accessory)` | Attaches the specified `Accessory` to the humanoid's parent. |  |
| `bool AddCustomStatus(string status)` | Adds a custom status to the `Humanoid`. | Deprecated |
| `bool AddStatus(Status status)` | Adds a named status to the character. | Deprecated |
| `void BuildRigFromAttachments()` | Assembles a tree of `Motor6D` joints by attaching together `Attachment` objects in a humanoid's character. |  |
| `void ChangeState(HumanoidStateType state)` | Sets the `Humanoid` to enter the given `HumanoidStateType`. |  |
| `void EquipTool(Instance tool)` | Makes the `Humanoid` equip the given `Tool`. |  |
| `Array GetAccessories()` | Returns an array of `Accessory` objects that the humanoid's parent is wearing. |  |
| `Limb GetLimb(Instance part)` | Returns the `Limb` enum that is associated with the given `Part`. |  |
| `Array GetPlayingAnimationTracks()` | Returns the animation tracks playing on the character. |  |
| `HumanoidStateType GetState()` | Returns the humanoid's current `HumanoidStateType`. |  |
| `bool GetStateEnabled(HumanoidStateType state)` | Returns whether a `HumanoidStateType` is enabled for the `Humanoid`. |  |
| `Array GetStatuses()` | Returns the character's standard and custom statuses. | Deprecated |
| `bool HasCustomStatus(string status)` | Checks whether the character has the named custom status. | Deprecated |
| `bool HasStatus(Status status)` | Checks whether the character has the specified status. | Deprecated |
| `Instance LoadAnimation(Instance animation)` | Loads an `Animation` onto a `Humanoid`, returning an `AnimationTrack` that can be used for playback. |  |
| `void Move(Vector3 moveDirection, bool relativeToCamera)` | Causes the `Humanoid` to walk in the given direction. |  |
| `void MoveTo(Vector3 location, Instance part)` | Causes the `Humanoid` to attempt to walk to the given location by setting the `Humanoid.WalkToPoint` and `Humanoid.WalkToPart` properties. |  |
| `void RemoveAccessories()` | Removes all `Accessory` objects worn by the humanoid's parent. |  |
| `bool RemoveCustomStatus(string status)` | Removes the named custom status from the character. | Deprecated |
| `bool RemoveStatus(Status status)` | Removes the defined status from the `Status` model in the `Humanoid`. | Deprecated |
| `void SetStateEnabled(HumanoidStateType state, bool enabled)` | Sets whether a given `HumanoidStateType` is enabled for the `Humanoid`. |  |
| `void TakeDamage(float amount)` | Reduces health by the specified amount unless a `ForceField` protects the character. |  |
| `void UnequipTools()` | Unequips any `Tool` equipped by the `Humanoid`. |  |
| `Instance loadAnimation(Instance animation)` | Another name for `LoadAnimation`. | Deprecated: use LoadAnimation |
| `void takeDamage(float amount)` | Another name for `TakeDamage`. | Deprecated: use TakeDamage |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event AnimationPlayed(Instance animationTrack)` | Fires when an `AnimationTrack` begins playing on the `Humanoid`. |  |
| `event Climbing(float speed)` | Fires when the speed at which a `Humanoid` is climbing changes. |  |
| `event CustomStatusAdded(string status)` | Fires when a status is added to the `Humanoid`. | Deprecated |
| `event CustomStatusRemoved(string status)` | Fires when a status is removed from the `Humanoid`. | Deprecated |
| `event Died()` | Fires when the `Humanoid` dies. |  |
| `event FallingDown(bool active)` | Fires when the `Humanoid` enters or leaves the `FallingDown` `HumanoidStateType`. |  |
| `event FreeFalling(bool active)` | Fires when the `Humanoid` enters or leaves the `Freefall` `HumanoidStateType`. |  |
| `event GettingUp(bool active)` | Fires when the `Humanoid` enters or leaves the `GettingUp` `HumanoidStateType`. |  |
| `event HealthChanged(float health)` | Fires when `Health` or `MaxHealth` changes and supplies the current health. |  |
| `event Jumping(bool active)` | Fires when the `Humanoid` enters and leaves the `Jumping` `HumanoidStateType`. |  |
| `event MoveToFinished(bool reached)` | Fires when the `Humanoid` finishes walking to a goal declared by `Humanoid.MoveTo`. |  |
| `event PlatformStanding(bool active)` | Fires when the `Humanoid` enters or leaves the `PlatformStanding` `HumanoidStateType`. |  |
| `event Ragdoll(bool active)` | Fires when the `Humanoid` enters or leaves the `Ragdoll` `HumanoidStateType`. |  |
| `event Running(float speed)` | Fires when the speed at which a `Humanoid` is running changes. |  |
| `event Seated(bool active, Instance currentSeatPart)` | Fires when a `Humanoid` either sits in a `Seat` or `VehicleSeat` or gets up. |  |
| `event StateChanged(HumanoidStateType old, HumanoidStateType new)` | Fires when the state of the `Humanoid` is changed. |  |
| `event StateEnabledChanged(HumanoidStateType state, bool isEnabled)` | Fires when `Humanoid.SetStateEnabled` is called on the `Humanoid`. |  |
| `event StatusAdded(Status status)` | Fires when a status is added to the `Humanoid`. | Deprecated |
| `event StatusRemoved(Status status)` | Fires when a status is removed from the `Humanoid`. | Deprecated |
| `event Strafing(bool active)` | Fires when the `Humanoid` enters or leaves the `StrafingNoPhysics` `HumanoidStateType`. |  |
| `event Swimming(float speed)` | Fires when the speed at which a `Humanoid` is swimming in `Terrain` water changes. |  |
| `event Touched(Instance touchingPart, Instance humanoidPart)` | Fires when one of the humanoid's limbs come in contact with another `BasePart`. |  |

Inherited members are listed on [Instance](Instance.md).
