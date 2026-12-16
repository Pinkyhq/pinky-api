# ContextActionService

A service used to bind user input to contextual actions.

Inherits: [Instance](Instance.md)

Service

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void BindAction(string actionName, Function functionToBind, bool createTouchButton, Tuple inputTypes)` | Bind user input to an action given an action handling function. |  |
| `void BindActionAtPriority(string actionName, Function functionToBind, bool createTouchButton, int priorityLevel, Tuple inputTypes)` | Behaves like `ContextActionService.BindAction` but also allows a priority to be assigned to the bound action for overlapping input types (higher before lower). |  |
| `void BindActionToInputTypes(string actionName, Function functionToBind, bool createTouchButton, Tuple inputTypes)` | Binds the supplied function to the specified input types. | Deprecated: use BindAction |
| `void BindActivate(UserInputType userInputTypeForActivation, KeyCode keyCodeForActivation)` | Binds an input to tool activation and click detection. |  |
| `Dictionary GetAllBoundActionInfo()` | Returns a table describing the bound actions. |  |
| `Dictionary GetBoundActionInfo(string actionName)` | Returns information about an action by its binding name. |  |
| `Instance GetButton(string actionName)` | Returns the `ImageButton` associated with a bound touch action. | Yields |
| `string GetCurrentLocalToolIcon()` | Returns the icon of the local player's equipped tool. |  |
| `void SetDescription(string actionName, string description)` | Given the name of a bound action with a touch button, sets the description of the action. |  |
| `void SetImage(string actionName, string image)` | If `actionName` key contains a bound action, then `image` is set as the image of the touch button. |  |
| `void SetPosition(string actionName, UDim2 position)` | Sets the position of a bound action's touch button. |  |
| `void SetTitle(string actionName, string title)` | Given the name of a bound action with a touch button, sets the text shown on the button. |  |
| `void UnbindAction(string actionName)` | Unbind an action from input given its name. |  |
| `void UnbindActivate(UserInputType userInputTypeForActivation, KeyCode keyCodeForActivation)` | Removes an activation binding for the given input. |  |
| `void UnbindAllActions()` | Removes all functions bound. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event LocalToolEquipped(Instance toolEquipped)` | Fires when the current player equips a `Tool`. |  |
| `event LocalToolUnequipped(Instance toolUnequipped)` | Fires when the current player unequips a `Tool`. |  |

Inherited members are listed on [Instance](Instance.md).
