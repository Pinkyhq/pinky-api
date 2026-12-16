# utf8

Provides functions for reading and writing UTF-8 text.

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `string utf8.char(...)` | Converts zero or more codepoints to UTF-8 byte sequences. |  |
| `number utf8.codepoint(s [, i [, j]])` | Returns the numeric code points starting in the specified byte range. |  |
| `function utf8.codes(s)` | Iterates over byte positions and their corresponding code points. |  |
| `number utf8.len(s [, i [, j]])` | Counts code points in a byte range and reports the location of invalid text. |  |
| `number utf8.offset(s, n [, i])` | Returns the position (in bytes) where the encoding of the `n`-th codepoint of `s` (counting from byte position `i`) starts. |  |

## Constants

| Signature | Description | Notes |
| --- | --- | --- |
| `string utf8.charpattern` | A string pattern that matches a single encoded character in valid UTF-8 text. |  |
