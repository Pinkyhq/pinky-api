# BindableFunction

Lets a script call another script and wait for its result on the same side of the network.

Inherits: [Instance](Instance.md)

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Tuple Invoke(Tuple arguments)` | Calls `OnInvoke` with the supplied arguments and returns its results. | Yields |

## Callbacks

| Signature | Description | Notes |
| --- | --- | --- |
| `callback OnInvoke(Tuple arguments)` | Callback for when the `BindableFunction` is invoked with `BindableFunction.Invoke`. |  |

Inherited members are listed on [Instance](Instance.md).
