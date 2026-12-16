# PriorityMethod

The rule for selecting the next job.

| Item | Value | Description |
| --- | --- | --- |
| LastError | 0 | Uses the most recent scheduling error. |
| AccumulatedError | 1 | Uses accumulated scheduling error. |
| FIFO | 2 | Runs jobs in the order they entered the queue. |
