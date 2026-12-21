# TaskScheduler

Stores job settings. The read-only fields have fixed values. `ThreadAffinity` is `1` and the others
are `0`. They cannot measure the work the game is doing.

Inherits: [Instance](Instance.md)

Service

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AreArbitersThrottled | bool | read and write | Whether job arbitration is throttled. | Does nothing |
| Concurrency | ConcurrencyModel | read and write | The policy for running jobs concurrently. | Does nothing |
| NumRunningJobs | double | read only | The number of jobs executing. |  |
| NumSleepingJobs | double | read only | The number of jobs asleep. |  |
| NumWaitingJobs | double | read only | The number of jobs waiting to run. |  |
| PriorityMethod | PriorityMethod | read and write | How the scheduler assigns priority to jobs. | Does nothing |
| SchedulerDutyCycle | double | read only | The average time divided by the average interval of the duty cycle. |  |
| SchedulerRate | double | read only | The current average rate of the task scheduler. |  |
| SleepAdjustMethod | SleepAdjustMethod | read and write | How the scheduler compensates for sleep timing. | Does nothing |
| ThreadAffinity | double | read only | The assignment of scheduler threads to processors. |  |
| ThreadPoolConfig | ThreadPoolConfig | read and write | The specified thread pooling configuration for the task scheduler. |  |
| ThreadPoolSize | int | read only | The current size of the thread pool. |  |
| ThrottledJobSleepTime | double | read and write | The sleep duration for throttled jobs. | Does nothing |

Inherited members are listed on [Instance](Instance.md).
