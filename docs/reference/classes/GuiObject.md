# GuiObject

Inherits: [GuiBase2d](GuiBase2d.md) › [GuiBase](GuiBase.md) › [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| Active | bool | read and write |  |
| AnchorPoint | Vector2 | read and write |  |
| BackgroundColor | BrickColor | read and write | Deprecated |
| BackgroundColor3 | Color3 | read and write |  |
| BackgroundTransparency | float | read and write |  |
| BorderColor | BrickColor | read and write | Deprecated |
| BorderColor3 | Color3 | read and write |  |
| BorderSizePixel | int | read and write |  |
| ClipsDescendants | bool | read and write |  |
| Draggable | bool | read and write |  |
| LayoutOrder | int | read and write |  |
| NextSelectionDown | Object | read and write |  |
| NextSelectionLeft | Object | read and write |  |
| NextSelectionRight | Object | read and write |  |
| NextSelectionUp | Object | read and write |  |
| Position | UDim2 | read and write |  |
| Rotation | float | read and write |  |
| Selectable | bool | read and write |  |
| SelectionImageObject | Object | read and write |  |
| Size | UDim2 | read and write |  |
| SizeConstraint | SizeConstraint | read and write |  |
| SizeFromContents | bool | read and write |  |
| Transparency | float | read and write |  |
| Visible | bool | read and write |  |
| ZIndex | int | read and write |  |

## Functions

| Signature | Notes |
| --- | --- |
| `bool TweenPosition(UDim2 endPosition, EasingDirection easingDirection, EasingStyle easingStyle, float time, bool override, Function callback)` |  |
| `bool TweenSize(UDim2 endSize, EasingDirection easingDirection, EasingStyle easingStyle, float time, bool override, Function callback)` |  |
| `bool TweenSizeAndPosition(UDim2 endSize, UDim2 endPosition, EasingDirection easingDirection, EasingStyle easingStyle, float time, bool override, Function callback)` |  |

## Events

| Signature | Notes |
| --- | --- |
| `event DragBegin(UDim2 initialPosition)` |  |
| `event DragStopped(int x, int y)` |  |
| `event InputBegan(Instance input)` |  |
| `event InputChanged(Instance input)` |  |
| `event InputEnded(Instance input)` |  |
| `event MouseEnter(int x, int y)` |  |
| `event MouseLeave(int x, int y)` |  |
| `event MouseMoved(int x, int y)` |  |
| `event MouseWheelBackward(int x, int y)` |  |
| `event MouseWheelForward(int x, int y)` |  |
| `event SelectionGained()` |  |
| `event SelectionLost()` |  |
| `event TouchLongPress(Array touchPositions, UserInputState state)` |  |
| `event TouchPan(Array touchPositions, Vector2 totalTranslation, Vector2 velocity, UserInputState state)` |  |
| `event TouchPinch(Array touchPositions, float scale, float velocity, UserInputState state)` |  |
| `event TouchRotate(Array touchPositions, float rotation, float velocity, UserInputState state)` |  |
| `event TouchSwipe(SwipeDirection swipeDirection, int numberOfTouches)` |  |
| `event TouchTap(Array touchPositions)` |  |

Inherited members are listed on [GuiBase2d](GuiBase2d.md), [GuiBase](GuiBase.md), [Instance](Instance.md).
