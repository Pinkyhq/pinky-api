# CustomEvent

Supplies a numeric value to connected `CustomEventReceiver` objects.

Inherits: [Instance](Instance.md)

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Objects GetAttachedReceivers()` | Returns the `CustomEventReceiver` objects connected to this event. |  |
| `void SetValue(float newValue)` | Updates the value sent to connected receivers. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event ReceiverConnected(Instance receiver)` | Fires when a receiver is connected to the `CustomEvent`. |  |
| `event ReceiverDisconnected(Instance receiver)` | Fires when a receiver is disconnected from the `CustomEvent`. |  |

Inherited members are listed on [Instance](Instance.md).
