# table

A library of table functions.

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `string table.concat(list [, sep [, i [, j]]])` | Returns the given range of table elements as a string where each element is separated by the given separator. |  |
| `value table.foreach(table, f)` | Calls `f` with each key and value. Stops and returns the first non-`nil` result, or returns no values at the end. |  |
| `value table.foreachi(table, f)` | Calls `f` with each array index and value in order. Stops and returns the first non-`nil` result, or returns no values at the end. |  |
| `number table.getn(table)` | Returns the length of the array portion of a table. |  |
| `void table.insert(list, [pos,] value)` | Inserts the provided value to the target position of the array. |  |
| `number table.maxn(table)` | Returns the largest positive numeric key, or zero if there is none. |  |
| `value table.remove(list [, pos])` | Removes and returns an array element, shifting later elements down to close the gap. |  |
| `void table.setn(table, n)` | Represents explicit array length assignment, which is unavailable. | Not available |
| `void table.sort(list [, comp])` | Sorts the array in place using the supplied comparison function or the default ordering. |  |
