# SortOrder

Used by `UIGridStyleLayout.SortOrder` to order the elements in the layout.

| Item | Value | Description |
| --- | --- | --- |
| Name | 0 | Elements are ordered by their `Instance.Name` in alphanumeric order. |
| Custom (deprecated) | 1 | Elements are ordered by the function passed to `UIGridStyleLayout.SetCustomSortFunction`. |
| LayoutOrder | 2 | Orders elements by increasing `GuiObject.LayoutOrder`. |
