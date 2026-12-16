# BindableEvent

Sends a one-way notification between scripts running on the same side of the network.

Inherits: [Instance](Instance.md)

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void Fire(Tuple arguments)` | Sends the arguments to listeners connected to `Event`. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event Event(Tuple arguments)` | Fires when any script calls the `BindableEvent.Fire` method on the same `BindableEvent` instance. |  |

Inherited members are listed on [Instance](Instance.md).
