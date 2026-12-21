# string

A library for searching, formatting, and transforming strings.

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Tuple string.byte(s [, i [, j]])` | Returns one number for each byte in the range. An empty range returns no values. |  |
| `string string.char(...)` | Builds a string from the supplied byte values. |  |
| `string string.dump(function)` | Returns a binary representation of a script function. |  |
| `Tuple string.find(s, pattern [, init [, plain]])` | Returns the first match's start and end indices followed by any captures, or `nil` if there is no match. |  |
| `string string.format(formatstring, ...)` | Formats the supplied values according to the first argument. |  |
| `function string.gmatch(s, pattern)` | Returns an iterator function that returns the next captures from pattern over the string `s` each time it's called. | Also `gfind` |
| `Tuple string.gsub(s, pattern, repl [, n])` | Returns the resulting string and the number of matches processed, up to `n` if supplied. |  |
| `number string.len(s)` | Returns the length of the string in bytes. |  |
| `string string.lower(s)` | Returns a copy of a string with all uppercase letters changed to lowercase. |  |
| `Tuple string.match(s, pattern [, init])` | Returns the first match's captures, or the whole match if there are no captures. Returns `nil` if no match is found. |  |
| `string string.rep(s, n)` | Returns a string that is the concatenation of `n` copies of the string `s`. |  |
| `string string.reverse(s)` | Returns a string that is the string `s` reversed. |  |
| `string string.sub(s, i [, j])` | Returns the substring of `s` that starts at `i` and continues until and including `j`. |  |
| `string string.upper(s)` | Returns a copy of a string with all lowercase letters changed to uppercase. |  |
