# Humanoid

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| AutoJumpEnabled | bool | read and write |  |
| AutoRotate | bool | read and write |  |
| CameraOffset | Vector3 | read and write |  |
| DisplayDistanceType | HumanoidDisplayDistanceType | read and write |  |
| Health | float | read and write |  |
| HealthDisplayDistance | float | read and write |  |
| HealthDisplayType | HumanoidHealthDisplayType | read and write |  |
| HipHeight | float | read and write |  |
| Jump | bool | read and write |  |
| JumpPower | float | read and write |  |
| LeftLeg | Object | read and write | Deprecated |
| MaxHealth | float | read and write |  |
| MaxSlopeAngle | float | read and write |  |
| MoveDirection | Vector3 | read only |  |
| NameDisplayDistance | float | read and write |  |
| NameOcclusion | NameOcclusion | read and write |  |
| PlatformStand | bool | read and write |  |
| RigType | HumanoidRigType | read and write |  |
| RightLeg | Object | read and write | Deprecated |
| RootPart | Object | read only |  |
| SeatPart | Object | read only |  |
| Sit | bool | read and write |  |
| TargetPoint | Vector3 | read and write |  |
| Torso | Object | read and write | Deprecated |
| WalkSpeed | float | read and write |  |
| WalkToPart | Object | read and write |  |
| WalkToPoint | Vector3 | read and write |  |
| maxHealth | float | read and write | Deprecated: use MaxHealth |

## Functions

| Signature | Notes |
| --- | --- |
| `void AddAccessory(Instance accessory)` |  |
| `bool AddCustomStatus(string status)` | Deprecated |
| `bool AddStatus(Status status)` | Deprecated |
| `void BuildRigFromAttachments()` |  |
| `void ChangeState(HumanoidStateType state)` |  |
| `void EquipTool(Instance tool)` |  |
| `Array GetAccessories()` |  |
| `Limb GetLimb(Instance part)` |  |
| `Array GetPlayingAnimationTracks()` |  |
| `HumanoidStateType GetState()` |  |
| `bool GetStateEnabled(HumanoidStateType state)` |  |
| `Array GetStatuses()` | Deprecated |
| `bool HasCustomStatus(string status)` | Deprecated |
| `bool HasStatus(Status status)` | Deprecated |
| `Instance LoadAnimation(Instance animation)` |  |
| `void Move(Vector3 moveDirection, bool relativeToCamera)` |  |
| `void MoveTo(Vector3 location, Instance part)` |  |
| `void RemoveAccessories()` |  |
| `bool RemoveCustomStatus(string status)` | Deprecated |
| `bool RemoveStatus(Status status)` | Deprecated |
| `void SetStateEnabled(HumanoidStateType state, bool enabled)` |  |
| `void TakeDamage(float amount)` |  |
| `void UnequipTools()` |  |
| `Instance loadAnimation(Instance animation)` | Deprecated: use LoadAnimation |
| `void takeDamage(float amount)` | Deprecated: use TakeDamage |

## Events

| Signature | Notes |
| --- | --- |
| `event AnimationPlayed(Instance animationTrack)` |  |
| `event Climbing(float speed)` |  |
| `event CustomStatusAdded(string status)` | Deprecated |
| `event CustomStatusRemoved(string status)` | Deprecated |
| `event Died()` |  |
| `event FallingDown(bool active)` |  |
| `event FreeFalling(bool active)` |  |
| `event GettingUp(bool active)` |  |
| `event HealthChanged(float health)` |  |
| `event Jumping(bool active)` |  |
| `event MoveToFinished(bool reached)` |  |
| `event PlatformStanding(bool active)` |  |
| `event Ragdoll(bool active)` |  |
| `event Running(float speed)` |  |
| `event Seated(bool active, Instance currentSeatPart)` |  |
| `event StateChanged(HumanoidStateType old, HumanoidStateType new)` |  |
| `event StateEnabledChanged(HumanoidStateType state, bool isEnabled)` |  |
| `event StatusAdded(Status status)` | Deprecated |
| `event StatusRemoved(Status status)` | Deprecated |
| `event Strafing(bool active)` |  |
| `event Swimming(float speed)` |  |
| `event Touched(Instance touchingPart, Instance humanoidPart)` |  |

Inherited members are listed on [Instance](Instance.md).
