# ContextActionPriority

The order in which actions receive the same input.

| Item | Value | Description |
| --- | --- | --- |
| Low | 1000 | Runs after higher priority actions. |
| Medium | 2000 | The middle priority, equal to `Default`. |
| Default | 2000 | The priority used by `BindAction`. |
| High | 3000 | Runs before lower priority actions. |
