# ConcurrencyModel

Describes how jobs may run together.

| Item | Value | Description |
| --- | --- | --- |
| Serial | 0 | Runs jobs one at a time. |
| Safe | 1 | Allows safe combinations of jobs. |
| Logical | 2 | Uses logical constraints to schedule concurrent jobs. |
| Empirical | 3 | Uses measured behavior to schedule concurrent jobs. |
