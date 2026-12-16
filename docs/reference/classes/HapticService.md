# HapticService

Provides haptic feedback to controllers and devices.

Inherits: [Instance](Instance.md)

Service · Not creatable

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Tuple GetMotor(UserInputType inputType, VibrationMotor vibrationMotor)` | Returns the current vibration value set to the specified `InputObject.UserInputType` and `VibrationMotor`. |  |
| `bool IsMotorSupported(UserInputType inputType, VibrationMotor vibrationMotor)` | Returns `true` if the specified motor is available to be used with the specified `UserInputType`. |  |
| `bool IsVibrationSupported(UserInputType inputType)` | Returns `true` if the specified `UserInputType` supports haptic feedback. |  |
| `void SetMotor(UserInputType inputType, VibrationMotor vibrationMotor, Tuple vibrationValues)` | Sets the vibration intensity of the specified `InputObject.UserInputType` and `VibrationMotor`. |  |

Inherited members are listed on [Instance](Instance.md).
