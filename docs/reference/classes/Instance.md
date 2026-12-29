# Instance

The base class for objects in the game tree.

Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Archivable | bool | read and write | Determines whether the instance can be saved or cloned. |  |
| ClassName | string | read only | The name of the class this instance belongs to. |  |
| Name | string | read and write | A non-unique identifier of the `Instance`. |  |
| Parent | Object | read and write | Determines the hierarchical parent of the `Instance`. |  |
| archivable | bool | read and write | Another name for `Archivable`. | Deprecated: use Archivable |
| className | string | read only | Another name for `ClassName`. | Deprecated: use ClassName |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void ClearAllChildren()` | This method destroys all of an instance's children. |  |
| `Instance Clone()` | Copies the instance and its descendants, skipping objects whose `Archivable` property is false. |  |
| `void Destroy()` | Unparents the instance, locks its parent, disconnects its signals, and destroys its children. |  |
| `Instance FindFirstAncestor(string name)` | Returns the first ancestor of the `Instance` whose `Instance.Name` is equal to the given name. |  |
| `Instance FindFirstAncestorOfClass(string className)` | Returns the nearest ancestor with the exact class name. |  |
| `Instance FindFirstAncestorWhichIsA(string className)` | Returns the nearest ancestor of the named class or any of its subclasses. |  |
| `Instance FindFirstChild(string name, bool recursive)` | Returns the first child with the given name, optionally searching all descendants. |  |
| `Instance FindFirstChildOfClass(string className)` | Returns the first child with the exact class name. |  |
| `Instance FindFirstChildWhichIsA(string className, bool recursive)` | Returns the first child of the given class or one of its subclasses. |  |
| `Objects GetChildren()` | Returns an array containing all of the instance's children. |  |
| `Array GetDescendants()` | Raises `Instance:GetDescendants() isn't enabled yet`. To visit all descendants, call `GetChildren()` on the instance and repeat for each child. | Not available |
| `string GetFullName()` | Returns a string describing the instance's ancestry. |  |
| `EventInstance GetPropertyChangedSignal(string property)` | Returns a signal that fires when the named property changes. |  |
| `bool IsA(string className)` | Returns whether this instance belongs to the named class or a subclass of it. |  |
| `bool IsAncestorOf(Instance descendant)` | Returns true if an `Instance` is an ancestor of the given descendant. |  |
| `bool IsDescendantOf(Instance ancestor)` | Returns `true` if an `Instance` is a descendant of the given ancestor. |  |
| `void Remove()` | Sets the object's `Parent` to `nil`, and does the same for all its descendants. | Deprecated |
| `Instance WaitForChild(string childName, double timeOut)` | Waits for a child with the given name and returns it, or returns `nil` if the supplied timeout expires. |  |
| `Objects children()` | Returns an array of the object's children. | Deprecated |
| `Instance clone()` | Another name for `Clone`. | Deprecated |
| `void destroy()` | Another name for `Destroy`. | Deprecated: use Destroy |
| `Instance findFirstChild(string name, bool recursive)` | Another name for `FindFirstChild`. | Deprecated |
| `Objects getChildren()` | Another name for `GetChildren`. | Deprecated |
| `bool isA(string className)` | Another name for `IsA`. | Deprecated |
| `bool isDescendantOf(Instance ancestor)` | Another name for `IsDescendantOf`. | Deprecated: use IsDescendantOf |
| `void remove()` | Another name for `Remove`. | Deprecated |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event AncestryChanged(Instance child, Instance parent)` | Fires when the `Instance.Parent` property of this object or one of its ancestors is changed. |  |
| `event Changed(Property property)` | Fires when a property changes and normally supplies the property's name. |  |
| `event ChildAdded(Instance child)` | Fires after an object is parented to this `Instance`. |  |
| `event ChildRemoved(Instance child)` | Fires after a child is removed from this `Instance`. |  |
| `event DescendantAdded(Instance descendant)` | Fires after a descendant is added to the `Instance`. |  |
| `event DescendantRemoving(Instance descendant)` | Fires immediately before a descendant of the `Instance` is removed. |  |
| `event childAdded(Instance child)` | Another name for `ChildAdded`. | Deprecated: use ChildAdded |
