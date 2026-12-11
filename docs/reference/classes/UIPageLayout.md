# UIPageLayout

Inherits: [UIGridStyleLayout](UIGridStyleLayout.md) › [UILayout](UILayout.md) › [UIComponent](UIComponent.md) › [UIBase](UIBase.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| Animated | bool | read and write |  |
| Circular | bool | read and write |  |
| CurrentPage | Object | read only |  |
| EasingDirection | EasingDirection | read and write |  |
| EasingStyle | EasingStyle | read and write |  |
| Padding | UDim | read and write |  |
| TweenTime | float | read and write |  |

## Functions

| Signature | Notes |
| --- | --- |
| `void JumpTo(Instance page)` |  |
| `void JumpToIndex(int index)` |  |
| `void Next()` |  |
| `void Previous()` |  |

## Events

| Signature | Notes |
| --- | --- |
| `event PageEnter(Instance page)` |  |
| `event PageLeave(Instance page)` |  |
| `event Stopped(Instance currentPage)` |  |

Inherited members are listed on [UIGridStyleLayout](UIGridStyleLayout.md), [UILayout](UILayout.md), [UIComponent](UIComponent.md), [UIBase](UIBase.md), [Instance](Instance.md).
