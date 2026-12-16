# CustomEventReceiver

Receives changes to the value supplied by a `CustomEvent`.

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Source | Object | read and write | Attaches the `CustomEventReceiver` object to a `CustomEvent`. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `float GetCurrentValue()` | Returns the current value of the receiver's `CustomEventReceiver.Source` property. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event EventConnected(Instance event)` | Fires when the receiver is attached to a different `CustomEvent`, when the `CustomEventReceiver.Source` property is changed. |  |
| `event EventDisconnected(Instance event)` | Fires when the receiver is attached to a different `CustomEvent` instance when the `CustomEventReceiver.Source` property is changed. |  |
| `event SourceValueChanged(float newValue)` | Fires when the source value changes and supplies the updated value. |  |

Inherited members are listed on [Instance](Instance.md).
