# UIGridStyleLayout

The base class for grid style UI layouts.

Inherits: [UILayout](UILayout.md) › [UIComponent](UIComponent.md) › [UIBase](UIBase.md) › [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AbsoluteContentSize | Vector2 | read only | The absolute size of space being taken up by the grid layout. |  |
| FillDirection | FillDirection | read and write | Determines the axis in which UI objects are laid out. |  |
| HorizontalAlignment | HorizontalAlignment | read and write | Determines the horizontal alignment of UI elements within the parent element. |  |
| SortOrder | SortOrder | read and write | Determines the order in which child UI objects are placed in a layout. |  |
| VerticalAlignment | VerticalAlignment | read and write | Determines the vertical alignment of UI elements within the parent element. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void ApplyLayout()` | Force re-layout of sibling UI elements. |  |
| `void SetCustomSortFunction(Function function)` | Supplies the comparison function for `SortOrder.Custom`. | Deprecated |

Inherited members are listed on [UILayout](UILayout.md), [UIComponent](UIComponent.md), [UIBase](UIBase.md), [Instance](Instance.md).
