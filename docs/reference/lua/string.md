# string

A library for searching, formatting, and transforming strings.

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `number string.byte(s [, i [, j]])` | Returns the numeric byte values in the requested range. |  |
| `string string.char(...)` | Builds a string from the supplied byte values. |  |
| `string string.dump(function)` | Returns a binary representation of a script function. |  |
| `number string.find(s, pattern [, init [, plain]])` | Looks for the first match of pattern in the string `s` and returns the indices of `s` where the occurrence starts and ends. |  |
| `string string.format(formatstring, ...)` | Formats the supplied values according to the first argument. |  |
| `function string.gmatch(s, pattern)` | Returns an iterator function that returns the next captures from pattern over the string `s` each time it's called. | Also `gfind` |
| `string string.gsub(s, pattern, repl [, n])` | Returns a copy of `s` in which all or the first `n` occurrences of the pattern are replaced with the given replacement. |  |
| `number string.len(s)` | Returns the length of the string in bytes. |  |
| `string string.lower(s)` | Returns a copy of a string with all uppercase letters changed to lowercase. |  |
| `string string.match(s, pattern [, init])` | Returns the captures of the first match, or the matched text if the pattern has no captures. |  |
| `string string.rep(s, n)` | Returns a string that is the concatenation of `n` copies of the string `s`. |  |
| `string string.reverse(s)` | Returns a string that is the string `s` reversed. |  |
| `string string.sub(s, i [, j])` | Returns the substring of `s` that starts at `i` and continues until and including `j`. |  |
| `string string.upper(s)` | Returns a copy of a string with all lowercase letters changed to uppercase. |  |
