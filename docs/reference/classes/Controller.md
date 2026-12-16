# Controller

The base class for controller objects, such as the `HumanoidController` object.

Inherits: [Instance](Instance.md)

Not creatable

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void BindButton(Button button, string caption)` | Activates an overriding bind on the specified button. |  |
| `bool GetButton(Button button)` | Returns whether or not `Button` is being pressed. |  |
| `void UnbindButton(Button button)` | Removes the bind on button. |  |
| `void bindButton(Button button, string caption)` | Another name for `BindButton`. | Deprecated: use BindButton |
| `bool getButton(Button button)` | Another name for `GetButton`. | Deprecated: use GetButton |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event ButtonChanged(Button button)` | Fires when the pressed state of a bound button is changed. |  |

Inherited members are listed on [Instance](Instance.md).
