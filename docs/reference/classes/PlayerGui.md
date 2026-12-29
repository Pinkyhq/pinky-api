# PlayerGui

A container that holds a player's UI.

Inherits: [BasePlayerGui](BasePlayerGui.md) › [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| CurrentScreenOrientation | ScreenOrientation | read only | Defaults to `LandscapeLeft`. The client does not update it when the device rotates. |  |
| ScreenOrientation | ScreenOrientation | read and write | Stores the player's preferred orientation. Changing it does not rotate the display. |  |
| SelectionImageObject | Object | read and write | Overrides the default selection adornment used for gamepads. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `float GetTopbarTransparency()` | Returns the top bar's transparency. The default is `0.5`. | LocalScript only. The `PlayerGui` must be a descendant of `game`. |
| `void SetTopbarTransparency(float transparency)` | Values below `0.25` set the transparency to `0`. Values of `0.25` or more set it to `0.5`. Nonfinite values have no effect. | LocalScript only. The `PlayerGui` must be a descendant of `game`. |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event TopbarTransparencyChangedSignal(float transparency)` | Fires when the top bar's transparency changes. |  |

Inherited members are listed on [BasePlayerGui](BasePlayerGui.md), [Instance](Instance.md).
