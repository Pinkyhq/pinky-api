# IntConstrainedValue

Stores an integer between `MinValue` and `MaxValue`.

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| ConstrainedValue | int | read and write | The integer stored within the bounds set by `MinValue` and `MaxValue`. |  |
| MaxValue | int | read and write | The highest number that the `IntConstrainedValue.Value` property can be. |  |
| MinValue | int | read and write | The lowest number that the `IntConstrainedValue.Value` property can be. |  |
| Value | int | read and write | Used to hold an integer value between `IntConstrainedValue.MinValue` and `IntConstrainedValue.MaxValue`. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event Changed(int value)` | Fires when `Value` changes and supplies the updated value. |  |
| `event changed(int value)` | Another name for `Changed`. | Deprecated: use Changed |

Inherited members are listed on [Instance](Instance.md).
