# StarterGui

Holds interface elements copied into each player's `PlayerGui`.

Inherits: [BasePlayerGui](BasePlayerGui.md) › [Instance](Instance.md)

Service

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| ResetPlayerGuiOnSpawn | bool | read and write | Whether to copy the starter interface into the player's interface again at each spawn. | Deprecated |
| ScreenOrientation | ScreenOrientation | read and write | Stores the preferred orientation. Changing it does not rotate the display. |  |
| ShowDevelopmentGui | bool | read and write | Whether to display the starter interface while editing. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Variant GetCore(string parameterName)` | Reads a value registered by the built-in interface scripts. | Yields |
| `bool GetCoreGuiEnabled(CoreGuiType coreGuiType)` | Returns whether the specified element of the built-in interface is enabled. |  |
| `void SetCore(string parameterName, Variant value)` | Calls a function registered by the built-in interface scripts. |  |
| `void SetCoreGuiEnabled(CoreGuiType coreGuiType, bool enabled)` | Shows or hides the specified element of the built-in interface. |  |

Inherited members are listed on [BasePlayerGui](BasePlayerGui.md), [Instance](Instance.md).
