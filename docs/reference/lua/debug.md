# debug

This library provides functions useful for debugging and profiling code.

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void debug.profilebegin(labelName)` | Starts profiling for a label. | Does nothing |
| `void debug.profileend()` | Stops profiling for the most recent label that `debug.profilebegin` opened. | Does nothing |
| `string debug.traceback()` | Returns a string describing the call stack. |  |
