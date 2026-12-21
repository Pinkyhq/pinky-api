# coroutine

Creates and controls threads that can suspend and resume execution.

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `thread coroutine.create(f)` | Creates a suspended coroutine that runs the supplied function when resumed. |  |
| `Tuple coroutine.resume(co [, val1, ...])` | Returns `true` followed by the yielded or returned values, or `false` followed by an error. |  |
| `thread coroutine.running()` | Returns the running coroutine, or `nil` on the main thread. |  |
| `string coroutine.status(co)` | Returns the state of the coroutine as a string. |  |
| `function coroutine.wrap(f)` | Creates a coroutine and returns a function that, when called, resumes the coroutine. |  |
| `Tuple coroutine.yield(...)` | Suspends execution of the coroutine. |  |
