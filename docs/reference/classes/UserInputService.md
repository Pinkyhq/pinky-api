# UserInputService

Detects available input devices and reports keyboard, pointer, touch, and controller input.

Inherits: [Instance](Instance.md)

Service · Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AccelerometerEnabled | bool | read only | Describes whether the user's device has an accelerometer. |  |
| GamepadEnabled | bool | read only | Describes whether the user's device has an available gamepad. |  |
| GyroscopeEnabled | bool | read only | Describes whether the user's device has a gyroscope. |  |
| KeyboardEnabled | bool | read only | Describes whether the user's device has a keyboard available. |  |
| ModalEnabled | bool | read and write | Whether to hide the built-in touch controls. |  |
| MouseBehavior | MouseBehavior | read and write | Determines whether the user's mouse can be moved freely or is locked. |  |
| MouseDeltaSensitivity | float | read and write | Scales the delta (change) output of the user's `Mouse`. |  |
| MouseEnabled | bool | read only | Describes whether the user's device has a mouse available. |  |
| MouseIconEnabled | bool | read and write | Determines whether the mouse icon is visible. |  |
| OnScreenKeyboardPosition | Vector2 | read only | Determines the position of the on-screen keyboard. |  |
| OnScreenKeyboardSize | Vector2 | read only | Determines the size of the on-screen keyboard. |  |
| OnScreenKeyboardVisible | bool | read only | Describes whether an on-screen keyboard is visible on the user's screen. |  |
| TouchEnabled | bool | read only | Describes whether the user's device has a touch screen available. |  |
| UserHeadCFrame | CoordinateFrame | read only | Describes the orientation and position of a user's head, if they are actively using a virtual reality headset. | Deprecated |
| VREnabled | bool | read only | Indicates whether the user is using a virtual reality headset. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `bool GamepadSupports(UserInputType gamepadNum, KeyCode gamepadKeyCode)` | Returns whether the given `UserInputType` gamepad supports a button corresponding with the given `KeyCode`. |  |
| `Array GetConnectedGamepads()` | Returns the input types of the connected gamepads. |  |
| `Instance GetDeviceAcceleration()` | Returns an `InputObject` that describes the device's current acceleration. |  |
| `Instance GetDeviceGravity()` | Returns an `InputObject` describing the device's current gravity vector. |  |
| `Tuple GetDeviceRotation()` | Returns an `InputObject` and a `CFrame` describing the device's current rotation vector. |  |
| `Instance GetFocusedTextBox()` | Returns the `TextBox` the client is focused on. |  |
| `bool GetGamepadConnected(UserInputType gamepadNum)` | Returns whether a gamepad with the given `UserInputType` is connected. |  |
| `Array GetGamepadState(UserInputType gamepadNum)` | Returns the state of each input on the specified gamepad. |  |
| `Array GetKeysPressed()` | Returns the input objects for the keys held down. |  |
| `UserInputType GetLastInputType()` | Returns the `UserInputType` associated with the user's most recent input. |  |
| `Array GetMouseButtonsPressed()` | Returns the input objects for the mouse buttons held down. |  |
| `Vector2 GetMouseDelta()` | Returns the mouse movement in pixels over the last rendered frame. |  |
| `Vector2 GetMouseLocation()` | Returns the mouse position in pixels relative to the upper left corner of the screen. |  |
| `Array GetNavigationGamepads()` | Returns an array of gamepads connected and enabled for `GuiObject` navigation in descending order of priority. |  |
| `Array GetSupportedGamepadKeyCodes(UserInputType gamepadNum)` | Lists the key codes supported by a gamepad. |  |
| `CoordinateFrame GetUserCFrame(UserCFrame type)` | Returns a `CFrame` describing the position and orientation of a specified virtual reality device. |  |
| `bool IsKeyDown(KeyCode keyCode)` | Returns whether the given `KeyCode` is held down. |  |
| `bool IsMouseButtonPressed(UserInputType mouseButton)` | Returns whether the given mouse button is held down. |  |
| `bool IsNavigationGamepad(UserInputType gamepadEnum)` | Returns whether the gamepad can navigate the interface. |  |
| `void RecenterUserHeadCFrame()` | Recenters the `CFrame` of the VR headset to the current orientation of the headset worn by the user. |  |
| `void SetNavigationGamepad(UserInputType gamepadEnum, bool enabled)` | Sets whether or not the specified gamepad can move the `GuiObject` navigator. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event DeviceAccelerationChanged(Instance acceleration)` | Fires when a user moves a device that has an accelerometer. |  |
| `event DeviceGravityChanged(Instance gravity)` | Fires when the force of gravity changes on a device that has an enabled accelerometer. |  |
| `event DeviceRotationChanged(Instance rotation, CoordinateFrame cframe)` | Fires when a user rotates a device that has a gyroscope. |  |
| `event GamepadConnected(UserInputType gamepadNum)` | Fires when a gamepad is connected to the client. |  |
| `event GamepadDisconnected(UserInputType gamepadNum)` | Fires when a gamepad is disconnected from the client. |  |
| `event InputBegan(Instance input, bool gameProcessedEvent)` | Fires when a user begins interacting with an input device such as a mouse or gamepad. |  |
| `event InputChanged(Instance input, bool gameProcessedEvent)` | Fires when a user changes how they're interacting with an input device such as a mouse or gamepad. |  |
| `event InputEnded(Instance input, bool gameProcessedEvent)` | Fires when a user stops interacting with an input device such as a mouse or gamepad. |  |
| `event JumpRequest()` | Fires whenever the client makes a request for their character to jump. |  |
| `event LastInputTypeChanged(UserInputType lastInputType)` | Fires whenever the client's `UserInputType` is changed. |  |
| `event TextBoxFocusReleased(Instance textboxReleased)` | Fires when the client loses focus on a `TextBox`. |  |
| `event TextBoxFocused(Instance textboxFocused)` | Fires when the client focuses on a `TextBox`. |  |
| `event TouchEnded(Instance touch, bool gameProcessedEvent)` | Fires when a user releases their finger from the screen of a `UserInputService.TouchEnabled` device. |  |
| `event TouchLongPress(Array touchPositions, UserInputState state, bool gameProcessedEvent)` | Fires when a user holds at least one finger for a short amount of time on the screen of a `UserInputService.TouchEnabled` device. |  |
| `event TouchMoved(Instance touch, bool gameProcessedEvent)` | Fires when a user moves their finger on the screen of a `UserInputService.TouchEnabled` device. |  |
| `event TouchPan(Array touchPositions, Vector2 totalTranslation, Vector2 velocity, UserInputState state, bool gameProcessedEvent)` | Fires when the user drags at least one finger on the screen of a `UserInputService.TouchEnabled` device. |  |
| `event TouchPinch(Array touchPositions, float scale, float velocity, UserInputState state, bool gameProcessedEvent)` | Fires when a user performs a pinch gesture on the screen of a `UserInputService.TouchEnabled` device. |  |
| `event TouchRotate(Array touchPositions, float rotation, float velocity, UserInputState state, bool gameProcessedEvent)` | Fires when a user rotates two fingers on the screen of a `UserInputService.TouchEnabled` device. |  |
| `event TouchStarted(Instance touch, bool gameProcessedEvent)` | Fires when a user places their finger on the screen of a `UserInputService.TouchEnabled` device. |  |
| `event TouchSwipe(SwipeDirection swipeDirection, int numberOfTouches, bool gameProcessedEvent)` | Fires when the player swipes across the touch screen. |  |
| `event TouchTap(Array touchPositions, bool gameProcessedEvent)` | Fires when a user taps their finger on the screen of a `UserInputService.TouchEnabled` device. |  |
| `event TouchTapInWorld(Vector2 position, bool processedByUI)` | Fires when a user taps their finger on the screen of a `UserInputService.TouchEnabled` device and the tap location is in the 3D world. |  |
| `event UserCFrameChanged(UserCFrame type, CoordinateFrame value)` | Fires when the `CFrame` of a specified Virtual Reality device changes. |  |
| `event WindowFocusReleased()` | Fires when the game window loses focus. |  |
| `event WindowFocused()` | Fires when the game window gains focus. |  |

Inherited members are listed on [Instance](Instance.md).
