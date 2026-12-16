# SkateboardController

Translates player input into throttle and steer axis values for a `SkateboardPlatform`.

Inherits: [Controller](Controller.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Steer | float | read only | The direction of movement, tied to the keys A and D. |  |
| Throttle | float | read only | The direction of movement, tied to the keys W and S. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event AxisChanged(string axis)` | Fires when any input state of the skateboard controller is updated. |  |

Inherited members are listed on [Controller](Controller.md), [Instance](Instance.md).
