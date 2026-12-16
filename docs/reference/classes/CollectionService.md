# CollectionService

A service which manages instance collections using assigned tags.

Inherits: [Instance](Instance.md)

Service

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void AddTag(Instance instance, string tag)` | Applies a tag to an `Instance`. |  |
| `Objects GetCollection(string class)` | Returns all instances of a given class which are in the `DataModel`. | Deprecated |
| `EventInstance GetInstanceAddedSignal(string tag)` | Returns a signal that fires when an instance acquires the specified tag. |  |
| `EventInstance GetInstanceRemovedSignal(string tag)` | Returns a signal that fires when an instance loses the specified tag. |  |
| `Objects GetTagged(string tag)` | Returns an array of instances in the game with a given tag. |  |
| `Array GetTags(Instance instance)` | Gets an array of all tags applied to a given instance. |  |
| `bool HasTag(Instance instance, string tag)` | Check whether an instance has a given tag. |  |
| `void RemoveTag(Instance instance, string tag)` | Removes a tag from an instance. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event ItemAdded(Instance instance)` | Fires when a `Configuration`, `CustomEvent`, `CustomEventReceiver`, `Dialog`, or `VehicleSeat` is added to the `DataModel`. | Deprecated |
| `event ItemRemoved(Instance instance)` | Fires when a `Configuration`, `CustomEvent`, `CustomEventReceiver`, `Dialog`, or `VehicleSeat` is removed from the `DataModel`. | Deprecated |

Inherited members are listed on [Instance](Instance.md).
