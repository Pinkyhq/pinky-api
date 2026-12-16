# TickCountSampleMethod

Controls the precision and performance trade-off used when sampling the current time.

| Item | Value | Description |
| --- | --- | --- |
| Fast | 0 | Compute time using a faster, but less precise method. |
| Benchmark | 1 | Dynamically decide between using `Fast` and `Precise` depending on the value of `DebugSettings.TickCountPreciseOverride`. |
| Precise | 2 | Compute time using a precise method. |
