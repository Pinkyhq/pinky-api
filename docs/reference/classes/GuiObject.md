# GuiObject

An abstract class for all 2D user interface objects.

Inherits: [GuiBase2d](GuiBase2d.md) › [GuiBase](GuiBase.md) › [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Active | bool | read and write | Determines whether the interface object consumes input. |  |
| AnchorPoint | Vector2 | read and write | Determines the origin point of a `GuiObject`, relative to its absolute size. |  |
| BackgroundColor | BrickColor | read and write | Determines the color of the `GuiObject` background. | Deprecated |
| BackgroundColor3 | Color3 | read and write | Determines the `GuiObject` background color. |  |
| BackgroundTransparency | float | read and write | Determines the transparency of the `GuiObject` background and border. |  |
| BorderColor | BrickColor | read and write | Determines the color of the `GuiObject` border. | Deprecated |
| BorderColor3 | Color3 | read and write | Determines the color of the `GuiObject` border. |  |
| BorderSizePixel | int | read and write | Determines the pixel width of the `GuiObject` border. |  |
| ClipsDescendants | bool | read and write | Determines whether portions of descendants outside the element's bounds are hidden. |  |
| Draggable | bool | read and write | Determines whether a `GuiObject` (and its descendants) can be dragged around the screen. |  |
| LayoutOrder | int | read and write | Controls the sort order of the `GuiObject` when used with a `UIGridStyleLayout`. |  |
| NextSelectionDown | Object | read and write | Sets the `GuiObject` which will be selected when the gamepad selector is moved downward. |  |
| NextSelectionLeft | Object | read and write | Sets the `GuiObject` which will be selected when the gamepad selector is moved to the left. |  |
| NextSelectionRight | Object | read and write | Sets the `GuiObject` which will be selected when the gamepad selector is moved to the right. |  |
| NextSelectionUp | Object | read and write | Sets the `GuiObject` which will be selected when the gamepad selector is moved upward. |  |
| Position | UDim2 | read and write | Determines the pixel and scalar position of the `GuiObject`. |  |
| Rotation | float | read and write | Determines the number of degrees by which the `GuiObject` is rotated. |  |
| Selectable | bool | read and write | Determine whether the `GuiObject` can be selected by a gamepad. |  |
| SelectionImageObject | Object | read and write | Overrides the default selection adornment used for gamepads. |  |
| Size | UDim2 | read and write | Determines the pixel and scalar size of the `GuiObject`. |  |
| SizeConstraint | SizeConstraint | read and write | Sets the `GuiObject.Size` axes that the `GuiObject` will be based on, relative to the size of its parent. |  |
| SizeFromContents | bool | read and write | The setting for sizing the object from its contents. |  |
| Transparency | float | read and write | A mixed property of `GuiObject.BackgroundTransparency` and `TextLabel.TextTransparency`. |  |
| Visible | bool | read and write | Determines whether the `GuiObject` and its descendants will be rendered. |  |
| ZIndex | int | read and write | Determines the order in which a `GuiObject` renders relative to others. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `bool TweenPosition(UDim2 endPosition, EasingDirection easingDirection, EasingStyle easingStyle, float time, bool override, Function callback)` | Smoothly moves a GUI to a `UDim2`. |  |
| `bool TweenSize(UDim2 endSize, EasingDirection easingDirection, EasingStyle easingStyle, float time, bool override, Function callback)` | Smoothly resizes a `GuiObject` to a `UDim2`. |  |
| `bool TweenSizeAndPosition(UDim2 endSize, UDim2 endPosition, EasingDirection easingDirection, EasingStyle easingStyle, float time, bool override, Function callback)` | Smoothly moves a GUI to a size and position. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event DragBegin(UDim2 initialPosition)` | Fires when a player begins dragging the object. |  |
| `event DragStopped(int x, int y)` | Fires when a player stops dragging the object. |  |
| `event InputBegan(Instance input)` | Fires when the player starts interacting with this interface element. |  |
| `event InputChanged(Instance input)` | Fires when an input interacting with this element changes. |  |
| `event InputEnded(Instance input)` | Fires when an interaction with this element ends. |  |
| `event MouseEnter(int x, int y)` | Fires when a user moves their mouse into a GUI element. |  |
| `event MouseLeave(int x, int y)` | Fires when a user moves their mouse out of a GUI element. |  |
| `event MouseMoved(int x, int y)` | Fires whenever a user moves their mouse while it is inside a GUI element. |  |
| `event MouseWheelBackward(int x, int y)` | Fires when a user scrolls their mouse wheel back when the mouse is over a GUI element. |  |
| `event MouseWheelForward(int x, int y)` | Fires when a user scrolls their mouse wheel forward when the mouse is over a GUI element. |  |
| `event SelectionGained()` | Fires when the `GuiObject` is being focused on with the Gamepad selector. |  |
| `event SelectionLost()` | Fires when the Gamepad selector stops focusing on the `GuiObject`. |  |
| `event TouchLongPress(Array touchPositions, UserInputState state)` | Fires when the player starts, continues and stops long-pressing the UI element. |  |
| `event TouchPan(Array touchPositions, Vector2 totalTranslation, Vector2 velocity, UserInputState state)` | Fires when the player moves their finger on the UI element. |  |
| `event TouchPinch(Array touchPositions, float scale, float velocity, UserInputState state)` | Fires when the player performs a pinch or pull gesture using two fingers on the UI element. |  |
| `event TouchRotate(Array touchPositions, float rotation, float velocity, UserInputState state)` | Fires when the player performs a rotation gesture using two fingers on the UI element. |  |
| `event TouchSwipe(SwipeDirection swipeDirection, int numberOfTouches)` | Fires when the player performs a swipe gesture on the UI element. |  |
| `event TouchTap(Array touchPositions)` | Fires when the player performs a tap gesture on the UI element. |  |

Inherited members are listed on [GuiBase2d](GuiBase2d.md), [GuiBase](GuiBase.md), [Instance](Instance.md).
