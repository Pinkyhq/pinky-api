# ServiceProvider

A base class for objects that manage services.

Inherits: [Instance](Instance.md)

Not creatable

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Instance FindService(string className)` | Returns the requested service if it already exists. |  |
| `Instance GetService(string className)` | Returns the service with the requested class name, creating it if it does not exist. |  |
| `Instance getService(string className)` | Another name for `GetService`. | Deprecated: use GetService |
| `Instance service(string className)` | Another name for `GetService`. | Deprecated: use GetService |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event Close()` | Fires when the current place is exited. |  |
| `event ServiceAdded(Instance service)` | Fires when a service is created. |  |
| `event ServiceRemoving(Instance service)` | Fires when a service is about to be removed. |  |

Inherited members are listed on [Instance](Instance.md).
