# Globals

Every script reaches these names without a prefix.

## Functions

| Signature | Notes |
| --- | --- |
| `Tuple assert(value [, message])` |  |
| `number collectgarbage("count")` |  |
| `void delay(delayTime, callback)` | Also `Delay` (deprecated) |
| `void dofile(filename)` | Not available; Deprecated |
| `number elapsedTime()` | Also `ElapsedTime` (deprecated) |
| `void error(message [, level])` |  |
| `number gcinfo()` |  |
| `table getfenv([f])` |  |
| `value getmetatable(object)` |  |
| `Instance Instance.new(className [, parent])` |  |
| `function ipairs(t)` |  |
| `void load(func [, chunkname])` | Not available; Deprecated |
| `table LoadLibrary(name)` | Deprecated |
| `void loadstring(string [, chunkname])` | Not available |
| `userdata newproxy([addMetatable])` |  |
| `Tuple next(table [, index])` |  |
| `function pairs(t)` |  |
| `bool pcall(f, ...)` | Also `ypcall` |
| `void print(...)` |  |
| `void printidentity([prefix])` | Deprecated |
| `bool rawequal(a, b)` |  |
| `value rawget(table, index)` |  |
| `table rawset(table, index, value)` |  |
| `value require(module)` |  |
| `Tuple select(index, ...)` |  |
| `function setfenv(f, table)` |  |
| `table setmetatable(table, metatable)` |  |
| `void spawn(callback)` | Also `Spawn` (deprecated) |
| `Instance stats()` | Deprecated; Also `Stats` (deprecated) |
| `number tick()` |  |
| `number time()` |  |
| `number tonumber(e [, base])` |  |
| `string tostring(e)` |  |
| `string type(v)` |  |
| `string typeof(v)` |  |
| `Tuple unpack(list [, i [, j]])` |  |
| `Instance UserSettings()` |  |
| `string version()` | Deprecated; Also `Version` (deprecated) |
| `Tuple wait([seconds])` | Also `Wait` (deprecated) |
| `void warn(...)` |  |
| `bool xpcall(f, err)` |  |

## Values

| Signature | Notes |
| --- | --- |
| `table _G` |  |
| `string _VERSION` |  |
| `Enums Enum` |  |
| `Instance game` | Also `Game` (deprecated) |
| `Instance script` |  |
| `table shared` |  |
| `Instance workspace` | Also `Workspace` (deprecated) |

## Libraries and data types

Libraries: [coroutine](coroutine.md) · [debug](debug.md) · [math](math.md) · [os](os.md) · [string](string.md) · [table](table.md) · [utf8](utf8.md)

Data types: [Axes](../types/Axes.md) · [BrickColor](../types/BrickColor.md) · [CFrame](../types/CFrame.md) · [CellId](../types/CellId.md) · [Color3](../types/Color3.md) · [ColorSequence](../types/ColorSequence.md) · [ColorSequenceKeypoint](../types/ColorSequenceKeypoint.md) · [Faces](../types/Faces.md) · [NumberRange](../types/NumberRange.md) · [NumberSequence](../types/NumberSequence.md) · [NumberSequenceKeypoint](../types/NumberSequenceKeypoint.md) · [PhysicalProperties](../types/PhysicalProperties.md) · [Ray](../types/Ray.md) · [Rect](../types/Rect.md) · [Region3](../types/Region3.md) · [Region3int16](../types/Region3int16.md) · [TweenInfo](../types/TweenInfo.md) · [UDim](../types/UDim.md) · [UDim2](../types/UDim2.md) · [Vector2](../types/Vector2.md) · [Vector2int16](../types/Vector2int16.md) · [Vector3](../types/Vector3.md) · [Vector3int16](../types/Vector3int16.md)
