# UIPageLayout

Positions sibling UI elements as full-size pages in a single row or column that users can scroll or animate through one page at a time.

Inherits: [UIGridStyleLayout](UIGridStyleLayout.md) › [UILayout](UILayout.md) › [UIComponent](UIComponent.md) › [UIBase](UIBase.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Animated | bool | read and write | Whether or not to animate transitions between pages. |  |
| Circular | bool | read and write | Whether or not the page layout wraps around at the ends. |  |
| CurrentPage | Object | read only | The page on display or the target of an ongoing transition. |  |
| EasingDirection | EasingDirection | read and write | The easing direction to use when performing an animation. |  |
| EasingStyle | EasingStyle | read and write | The easing style to use when performing an animation. |  |
| Padding | UDim | read and write | Determines the amount that pages are separated from each other by. |  |
| TweenTime | float | read and write | The length of the animation. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void JumpTo(Instance page)` | If the `page` is in the `UIPageLayout`, then it sets `UIPageLayout.CurrentPage` to it and animates to it. |  |
| `void JumpToIndex(int index)` | Changes the displayed page to the one at the supplied zero-based index. |  |
| `void Next()` | Moves to the next page in the layout. |  |
| `void Previous()` | Moves to the preceding page in the layout. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event PageEnter(Instance page)` | Fires when a page comes into view, and is going to be rendered. |  |
| `event PageLeave(Instance page)` | Fires when a page moves out of view. |  |
| `event Stopped(Instance currentPage)` | Fires when an animation to `UIPageLayout.CurrentPage` is completed without being canceled, and the view stops scrolling. |  |

Inherited members are listed on [UIGridStyleLayout](UIGridStyleLayout.md), [UILayout](UILayout.md), [UIComponent](UIComponent.md), [UIBase](UIBase.md), [Instance](Instance.md).
