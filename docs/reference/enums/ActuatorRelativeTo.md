# ActuatorRelativeTo

Determines the coordinate frame in which a mover constraint's directional properties are expressed.

| Item | Value | Description |
| --- | --- | --- |
| Attachment0 | 0 | The directional property is interpreted in the local coordinate frame of `Constraint.Attachment0`, rotating with its parent part. |
| Attachment1 | 1 | The directional property is interpreted in the local coordinate frame of `Constraint.Attachment1`, rotating with its parent part. |
| World | 2 | The directional property is interpreted in world-space coordinates, remaining constant regardless of part orientation. |
