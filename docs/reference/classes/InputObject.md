# InputObject

An object created when an input begins that describes a particular user input.

Inherits: [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Delta | Vector3 | read and write | A `Vector3` describing the delta between input movements. |  |
| KeyCode | KeyCode | read and write | Contains an Enum that describes the kind of input used. |  |
| Position | Vector3 | read and write | A `Vector3` describing the positional value of this input. |  |
| UserInputState | UserInputState | read and write | Describes the state of an input being performed, following a specific flow depending on the `InputObject.UserInputType`. |  |
| UserInputType | UserInputType | read and write | Describes the kind of input being performed (mouse, keyboard, gamepad, touch, etc.). |  |

Inherited members are listed on [Instance](Instance.md).
