# DoubleConstrainedValue

Stores a number between `MinValue` and `MaxValue`.

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| ConstrainedValue | double | read and write | The number stored within the bounds set by `MinValue` and `MaxValue`. |  |
| MaxValue | double | read and write | The highest number that the `DoubleConstrainedValue.Value` property can be. |  |
| MinValue | double | read and write | The lowest number that the `DoubleConstrainedValue.Value` property can be. |  |
| Value | double | read and write | Used to hold a number value between `DoubleConstrainedValue.MinValue` and `DoubleConstrainedValue.MaxValue`. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event Changed(double value)` | Fires when `Value` changes and supplies the updated value. |  |
| `event changed(double value)` | Another name for `Changed`. | Deprecated: use Changed |

Inherited members are listed on [Instance](Instance.md).
