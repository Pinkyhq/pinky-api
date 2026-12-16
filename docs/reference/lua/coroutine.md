# coroutine

Creates and controls threads that can suspend and resume execution.

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `thread coroutine.create(f)` | Creates a suspended coroutine that runs the supplied function when resumed. |  |
| `bool coroutine.resume(co [, val1, ...])` | Starts or continues the execution of coroutine `co`. |  |
| `thread coroutine.running()` | Returns the running coroutine. |  |
| `string coroutine.status(co)` | Returns the state of the coroutine as a string. |  |
| `function coroutine.wrap(f)` | Creates a coroutine and returns a function that, when called, resumes the coroutine. |  |
| `Tuple coroutine.yield(...)` | Suspends execution of the coroutine. |  |
