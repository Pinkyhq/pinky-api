# PhysicsService

Manages collision groups and determines which groups can collide.

Inherits: [Instance](Instance.md)

Service

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `bool CollisionGroupContainsPart(string name, Instance part)` | Returns whether the part is in the collision group. |  |
| `void CollisionGroupSetCollidable(string name1, string name2, bool collidable)` | Sets the collision status between two groups. |  |
| `bool CollisionGroupsAreCollidable(string name1, string name2)` | Returns whether the two groups will collide. |  |
| `int CreateCollisionGroup(string name)` | Creates a collision group with the given name, and returns the ID of the created group. |  |
| `int GetCollisionGroupId(string name)` | Returns the ID of the collision group with the specified name. |  |
| `string GetCollisionGroupName(int name)` | Returns the name of the group with the corresponding ID. |  |
| `Array GetCollisionGroups()` | Returns a table with info on all of the place's collision groups. |  |
| `int GetMaxCollisionGroups()` | Returns the maximum number of collision groups. |  |
| `void RemoveCollisionGroup(string name)` | Removes the collision group with the given name. |  |
| `void RenameCollisionGroup(string from, string to)` | Changes the name of the specified collision group. |  |
| `void SetPartCollisionGroup(Instance part, string name)` | Sets the collision group of a part. |  |

Inherited members are listed on [Instance](Instance.md).
