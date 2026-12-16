# os

This library provides functions related to time and date.

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `table os.date("*t" or "!*t" [, time])` | Returns a table of local or UTC date and time fields for the specified time. |  |
| `number os.difftime(t2 [, t1])` | Returns the number of seconds from one time to another. |  |
| `number os.time([table])` | Returns the time in seconds since the epoch, using the given date table or the system clock. |  |
