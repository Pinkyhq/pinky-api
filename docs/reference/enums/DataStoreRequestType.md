# DataStoreRequestType

Indicates the type of data store request being made.

| Item | Value | Description |
| --- | --- | --- |
| GetAsync | 0 | Refers to `GlobalDataStore.GetAsync` and the read of `GlobalDataStore.UpdateAsync`. |
| SetIncrementAsync | 1 | Writes or increments a value in a standard data store. |
| UpdateAsync | 2 | Refers to `GlobalDataStore.UpdateAsync`. |
| GetSortedAsync | 3 | Refers to `OrderedDataStore.GetSortedAsync`. |
| SetIncrementSortedAsync | 4 | Writes or increments a value in an ordered data store. |
| OnUpdate | 5 | Refers to `GlobalDataStore.OnUpdate`. |
