# HapticService

Stores vibration values for each input type and motor. The client does not drive a physical motor.

Inherits: [Instance](Instance.md)

Service · Not creatable

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Tuple GetMotor(UserInputType inputType, VibrationMotor vibrationMotor)` | Returns the values stored for this input type and motor, or no values if none were stored. |  |
| `bool IsMotorSupported(UserInputType inputType, VibrationMotor vibrationMotor)` | Returns `false`. |  |
| `bool IsVibrationSupported(UserInputType inputType)` | Returns `false`. |  |
| `void SetMotor(UserInputType inputType, VibrationMotor vibrationMotor, Tuple vibrationValues)` | Stores the supplied values for `GetMotor`. Passing no values or using `Enum.UserInputType.None` logs an error. |  |

Inherited members are listed on [Instance](Instance.md).
