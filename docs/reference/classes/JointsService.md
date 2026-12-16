# JointsService

A service that stores joints created by surface connections.

Inherits: [Instance](Instance.md)

Service · Not creatable

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void ClearJoinAfterMoveJoints()` | Clears the joint previews shown by `ShowPermissibleJoints`. |  |
| `void CreateJoinAfterMoveJoints()` | Updates all visible joints for the parts assigned by the `JointsService.SetJoinAfterMoveTarget` and `JointsService.SetJoinAfterMoveInstance` methods. |  |
| `void SetJoinAfterMoveInstance(Instance joinInstance)` | Sets the `PVInstance` that will be connected with the target `PVInstance` specified by `JointsService.SetJoinAfterMoveTarget`. |  |
| `void SetJoinAfterMoveTarget(Instance joinTarget)` | Sets the `PVInstance` that will be connected with the `PVInstance` specified by `JointsService.SetJoinAfterMoveInstance`. |  |
| `void ShowPermissibleJoints()` | Displays the surface joints that could be formed between parts. |  |

Inherited members are listed on [Instance](Instance.md).
