# PhysicsSendMethod

How physics updates are selected for transmission.

| Item | Value | Description |
| --- | --- | --- |
| ErrorComputation | 0 | Ranks updates by estimated error. |
| ErrorComputation2 | 1 | Uses the second error calculation. |
| RoundRobin | 2 | Visits objects in turn. |
| TopNErrors | 3 | Sends the updates with the largest errors. |
