# PlayerGui

A container that holds a player's UI.

Inherits: [BasePlayerGui](BasePlayerGui.md) › [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| CurrentScreenOrientation | ScreenOrientation | read only | Describes the player's current screen orientation. |  |
| ScreenOrientation | ScreenOrientation | read and write | Sets the preferred screen orientation mode for this player, if on a mobile device. |  |
| SelectionImageObject | Object | read and write | Overrides the default selection adornment used for gamepads. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `float GetTopbarTransparency()` | Returns the transparency of the Topbar. |  |
| `void SetTopbarTransparency(float transparency)` | Sets the transparency of the top bar. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event TopbarTransparencyChangedSignal(float transparency)` | Fires when the top bar's transparency changes. |  |

Inherited members are listed on [BasePlayerGui](BasePlayerGui.md), [Instance](Instance.md).
