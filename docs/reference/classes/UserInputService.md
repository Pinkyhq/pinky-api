# UserInputService

Inherits: [Instance](Instance.md)

Service · Not creatable

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| AccelerometerEnabled | bool | read only |  |
| GamepadEnabled | bool | read only |  |
| GyroscopeEnabled | bool | read only |  |
| KeyboardEnabled | bool | read only |  |
| ModalEnabled | bool | read and write |  |
| MouseBehavior | MouseBehavior | read and write |  |
| MouseDeltaSensitivity | float | read and write |  |
| MouseEnabled | bool | read only |  |
| MouseIconEnabled | bool | read and write |  |
| OnScreenKeyboardPosition | Vector2 | read only |  |
| OnScreenKeyboardSize | Vector2 | read only |  |
| OnScreenKeyboardVisible | bool | read only |  |
| TouchEnabled | bool | read only |  |
| UserHeadCFrame | CoordinateFrame | read only | Deprecated |
| VREnabled | bool | read only |  |

## Functions

| Signature | Notes |
| --- | --- |
| `bool GamepadSupports(UserInputType gamepadNum, KeyCode gamepadKeyCode)` |  |
| `Array GetConnectedGamepads()` |  |
| `Instance GetDeviceAcceleration()` |  |
| `Instance GetDeviceGravity()` |  |
| `Tuple GetDeviceRotation()` |  |
| `Instance GetFocusedTextBox()` |  |
| `bool GetGamepadConnected(UserInputType gamepadNum)` |  |
| `Array GetGamepadState(UserInputType gamepadNum)` |  |
| `Array GetKeysPressed()` |  |
| `UserInputType GetLastInputType()` |  |
| `Array GetMouseButtonsPressed()` |  |
| `Vector2 GetMouseDelta()` |  |
| `Vector2 GetMouseLocation()` |  |
| `Array GetNavigationGamepads()` |  |
| `Array GetSupportedGamepadKeyCodes(UserInputType gamepadNum)` |  |
| `CoordinateFrame GetUserCFrame(UserCFrame type)` |  |
| `bool IsKeyDown(KeyCode keyCode)` |  |
| `bool IsMouseButtonPressed(UserInputType mouseButton)` |  |
| `bool IsNavigationGamepad(UserInputType gamepadEnum)` |  |
| `void RecenterUserHeadCFrame()` |  |
| `void SetNavigationGamepad(UserInputType gamepadEnum, bool enabled)` |  |

## Events

| Signature | Notes |
| --- | --- |
| `event DeviceAccelerationChanged(Instance acceleration)` |  |
| `event DeviceGravityChanged(Instance gravity)` |  |
| `event DeviceRotationChanged(Instance rotation, CoordinateFrame cframe)` |  |
| `event GamepadConnected(UserInputType gamepadNum)` |  |
| `event GamepadDisconnected(UserInputType gamepadNum)` |  |
| `event InputBegan(Instance input, bool gameProcessedEvent)` |  |
| `event InputChanged(Instance input, bool gameProcessedEvent)` |  |
| `event InputEnded(Instance input, bool gameProcessedEvent)` |  |
| `event JumpRequest()` |  |
| `event LastInputTypeChanged(UserInputType lastInputType)` |  |
| `event TextBoxFocusReleased(Instance textboxReleased)` |  |
| `event TextBoxFocused(Instance textboxFocused)` |  |
| `event TouchEnded(Instance touch, bool gameProcessedEvent)` |  |
| `event TouchLongPress(Array touchPositions, UserInputState state, bool gameProcessedEvent)` |  |
| `event TouchMoved(Instance touch, bool gameProcessedEvent)` |  |
| `event TouchPan(Array touchPositions, Vector2 totalTranslation, Vector2 velocity, UserInputState state, bool gameProcessedEvent)` |  |
| `event TouchPinch(Array touchPositions, float scale, float velocity, UserInputState state, bool gameProcessedEvent)` |  |
| `event TouchRotate(Array touchPositions, float rotation, float velocity, UserInputState state, bool gameProcessedEvent)` |  |
| `event TouchStarted(Instance touch, bool gameProcessedEvent)` |  |
| `event TouchSwipe(SwipeDirection swipeDirection, int numberOfTouches, bool gameProcessedEvent)` |  |
| `event TouchTap(Array touchPositions, bool gameProcessedEvent)` |  |
| `event TouchTapInWorld(Vector2 position, bool processedByUI)` |  |
| `event UserCFrameChanged(UserCFrame type, CoordinateFrame value)` |  |
| `event WindowFocusReleased()` |  |
| `event WindowFocused()` |  |

Inherited members are listed on [Instance](Instance.md).
