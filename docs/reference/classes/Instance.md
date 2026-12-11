# Instance

Not creatable

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| Archivable | bool | read and write |  |
| ClassName | string | read only |  |
| Name | string | read and write |  |
| Parent | Object | read and write |  |
| archivable | bool | read and write | Deprecated: use Archivable |
| className | string | read only | Deprecated: use ClassName |

## Functions

| Signature | Notes |
| --- | --- |
| `void ClearAllChildren()` |  |
| `Instance Clone()` |  |
| `void Destroy()` |  |
| `Instance FindFirstAncestor(string name)` |  |
| `Instance FindFirstAncestorOfClass(string className)` |  |
| `Instance FindFirstAncestorWhichIsA(string className)` |  |
| `Instance FindFirstChild(string name, bool recursive)` |  |
| `Instance FindFirstChildOfClass(string className)` |  |
| `Instance FindFirstChildWhichIsA(string className, bool recursive)` |  |
| `Objects GetChildren()` |  |
| `Array GetDescendants()` |  |
| `string GetFullName()` |  |
| `EventInstance GetPropertyChangedSignal(string property)` |  |
| `bool IsA(string className)` |  |
| `bool IsAncestorOf(Instance descendant)` |  |
| `bool IsDescendantOf(Instance ancestor)` |  |
| `void Remove()` | Deprecated |
| `Instance WaitForChild(string childName, double timeOut)` |  |
| `Objects children()` | Deprecated |
| `Instance clone()` | Deprecated |
| `void destroy()` | Deprecated: use Destroy |
| `Instance findFirstChild(string name, bool recursive)` | Deprecated |
| `Objects getChildren()` | Deprecated |
| `bool isA(string className)` | Deprecated |
| `bool isDescendantOf(Instance ancestor)` | Deprecated: use IsDescendantOf |
| `void remove()` | Deprecated |

## Events

| Signature | Notes |
| --- | --- |
| `event AncestryChanged(Instance child, Instance parent)` |  |
| `event Changed(Property property)` |  |
| `event ChildAdded(Instance child)` |  |
| `event ChildRemoved(Instance child)` |  |
| `event DescendantAdded(Instance descendant)` |  |
| `event DescendantRemoving(Instance descendant)` |  |
| `event childAdded(Instance child)` | Deprecated: use ChildAdded |
