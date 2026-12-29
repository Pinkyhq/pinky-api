# Globals

Scripts can use these functions and values to work with the game, manage execution, and inspect data.

Every script reaches these names without a prefix.

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Tuple assert(value [, message])` | Returns all arguments unless the first is `false` or `nil`. In those cases it raises the supplied message or a default error. |  |
| `number collectgarbage("count")` | Reports memory use in kilobytes for the only supported option, `count`. |  |
| `void delay(delayTime, callback)` | Schedules a callback to run after at least the specified number of seconds. | Also `Delay` (deprecated) |
| `void dofile(filename)` | Raises an error because scripts cannot execute files by name. | Not available; Deprecated |
| `number elapsedTime()` | Returns a running clock in seconds with an arbitrary starting point. | Also `ElapsedTime` (deprecated) |
| `void error(message [, level])` | Halts thread execution and throws an error. |  |
| `number gcinfo()` | Returns the total memory heap size in kilobytes. |  |
| `table getfenv([f])` | Returns the environment of the specified function or stack level. |  |
| `value getmetatable(object)` | Returns the metatable of the given value. |  |
| `Instance Instance.new(className [, parent])` | Creates an instance of the named class and optionally assigns a parent. |  |
| `Tuple ipairs(t)` | Returns an iterator, the table and `0`. Iteration starts at index one and stops at the first missing value. |  |
| `void load(func [, chunkname])` | Raises an error because loading code from a reader function is unavailable. | Not available; Deprecated |
| `table LoadLibrary(name)` | Loads a built-in script library by name. | Deprecated |
| `void loadstring(string [, chunkname])` | Raises `loadstring() is not available`. | Not available |
| `userdata newproxy([addMetatable])` | Creates a blank `userdata`, with the option for it to have a metatable. |  |
| `Tuple next(table [, index])` | Returns the next key and value in a table, or `nil` at the end. |  |
| `Tuple pairs(t)` | Returns an iterator, the table and `nil` for use in a generic `for` loop. |  |
| `Tuple pcall(f, ...)` | Returns `true` followed by the function's results, or `false` followed by the error. | Also `ypcall` |
| `void print(...)` | Prints all provided values to the output. |  |
| `void printidentity([prefix])` | Prints the execution identity of the calling thread with an optional prefix. | Deprecated |
| `bool rawequal(a, b)` | Checks equality without invoking either value's metamethods. |  |
| `value rawget(table, index)` | Reads a table entry without invoking a metamethod. |  |
| `table rawset(table, index, value)` | Writes a table entry without invoking a metamethod. |  |
| `value require(module)` | Runs a `ModuleScript` if needed and returns its cached result. |  |
| `Tuple select(index, ...)` | Returns the arguments starting at the specified index, or the argument count for a hash sign. |  |
| `function setfenv(f, table)` | Sets the environment and returns the function. Level `0` changes the current thread's environment and returns no values. |  |
| `table setmetatable(table, metatable)` | Sets the given table's metatable. |  |
| `void spawn(callback)` | Schedules a function to run in a separate thread. | Also `Spawn` (deprecated) |
| `Instance stats()` | Returns the service that provides engine statistics. | Deprecated; Also `Stats` (deprecated) |
| `number tick()` | Returns the local wall clock in seconds since the epoch. |  |
| `number time()` | Returns the accumulated simulation time in seconds. |  |
| `number tonumber(e [, base])` | Returns the provided value converted to a number, or `nil` if impossible. |  |
| `string tostring(e)` | Converts the supplied value to a string. |  |
| `string type(v)` | Returns the basic type of the provided object. |  |
| `string typeof(v)` | Returns a type name that distinguishes engine values such as `Vector3` and `Instance`. |  |
| `Tuple unpack(list [, i [, j]])` | Returns the elements in the specified range as separate results. |  |
| `Instance UserSettings()` | Returns the object that holds the player's settings. |  |
| `string version()` | Returns the engine version as a string. | Deprecated; Also `Version` (deprecated) |
| `Tuple wait([seconds])` | Suspends the thread for at least the requested delay and returns the elapsed time and the heartbeat clock in seconds. | Also `Wait` (deprecated) |
| `void warn(...)` | Writes the supplied values to the output as a warning. |  |
| `Tuple xpcall(f, err)` | Returns `true` followed by the function's results, or `false` followed by the error handler's result. |  |

## Values

| Signature | Description | Notes |
| --- | --- | --- |
| `table _G` | A table that is shared between all scripts of the same context level. |  |
| `string _VERSION` | The interpreter's version string. |  |
| `Enums Enum` | Gives access to [enum types and their items](../types/Enums.md). |  |
| `Instance game` | The `DataModel` at the root of the place's object tree. | Also `Game` (deprecated) |
| `Instance script` | The script or module executing this code. |  |
| `table shared` | A table shared between all code running at the same execution context level. |  |
| `Instance workspace` | The `Workspace` service that holds the game world. | Also `Workspace` (deprecated) |

## Libraries and data types

Libraries: [coroutine](coroutine.md) · [debug](debug.md) · [math](math.md) · [os](os.md) · [string](string.md) · [table](table.md) · [utf8](utf8.md)

Data types: [Axes](../types/Axes.md) · [BrickColor](../types/BrickColor.md) · [CFrame](../types/CFrame.md) · [CellId](../types/CellId.md) · [Color3](../types/Color3.md) · [ColorSequence](../types/ColorSequence.md) · [ColorSequenceKeypoint](../types/ColorSequenceKeypoint.md) · [Faces](../types/Faces.md) · [NumberRange](../types/NumberRange.md) · [NumberSequence](../types/NumberSequence.md) · [NumberSequenceKeypoint](../types/NumberSequenceKeypoint.md) · [PhysicalProperties](../types/PhysicalProperties.md) · [Ray](../types/Ray.md) · [Rect](../types/Rect.md) · [Region3](../types/Region3.md) · [Region3int16](../types/Region3int16.md) · [TweenInfo](../types/TweenInfo.md) · [UDim](../types/UDim.md) · [UDim2](../types/UDim2.md) · [Vector2](../types/Vector2.md) · [Vector2int16](../types/Vector2int16.md) · [Vector3](../types/Vector3.md) · [Vector3int16](../types/Vector3int16.md)
