# LuaSourceContainer

The base class for objects that contain script code.

Inherits: [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| CurrentEditor | Object | not scriptable | An editor-only field that defaults to `nil`. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event LockGrantedOrNot(bool granted)` | Reports whether a request for exclusive editing access succeeded. | Not available |
| `event LostLock()` | Signals that exclusive editing access has ended. | Not available |
| `event RequestLock()` | Requests exclusive editing access. | Not available |

Inherited members are listed on [Instance](Instance.md).
