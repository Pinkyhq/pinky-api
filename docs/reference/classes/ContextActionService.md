# ContextActionService

Inherits: [Instance](Instance.md)

Service

## Functions

| Signature | Notes |
| --- | --- |
| `void BindAction(string actionName, Function functionToBind, bool createTouchButton, Tuple inputTypes)` |  |
| `void BindActionAtPriority(string actionName, Function functionToBind, bool createTouchButton, int priorityLevel, Tuple inputTypes)` |  |
| `void BindActionToInputTypes(string actionName, Function functionToBind, bool createTouchButton, Tuple inputTypes)` | Deprecated: use BindAction |
| `void BindActivate(UserInputType userInputTypeForActivation, KeyCode keyCodeForActivation)` |  |
| `Dictionary GetAllBoundActionInfo()` |  |
| `Dictionary GetBoundActionInfo(string actionName)` |  |
| `Instance GetButton(string actionName)` | Yields |
| `string GetCurrentLocalToolIcon()` |  |
| `void SetDescription(string actionName, string description)` |  |
| `void SetImage(string actionName, string image)` |  |
| `void SetPosition(string actionName, UDim2 position)` |  |
| `void SetTitle(string actionName, string title)` |  |
| `void UnbindAction(string actionName)` |  |
| `void UnbindActivate(UserInputType userInputTypeForActivation, KeyCode keyCodeForActivation)` |  |
| `void UnbindAllActions()` |  |

## Events

| Signature | Notes |
| --- | --- |
| `event LocalToolEquipped(Instance toolEquipped)` |  |
| `event LocalToolUnequipped(Instance toolUnequipped)` |  |

Inherited members are listed on [Instance](Instance.md).
