# CollisionFidelity

Determines behavior of the collision hitbox for `MeshPart` and `PartOperation` instances.

| Item | Value | Description |
| --- | --- | --- |
| Default | 0 | Uses a convex decomposition to approximate the shape. |
| Hull | 1 | Collision model uses the convex hull of the visual mesh. |
| Box | 2 | Collision model uses a bounding box that encompasses the visual mesh. |
