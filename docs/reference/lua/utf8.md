# utf8

Provides functions for reading and writing UTF-8 text.

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `string utf8.char(...)` | Converts zero or more codepoints to UTF-8 byte sequences. |  |
| `Tuple utf8.codepoint(s [, i [, j]])` | Returns one number for each code point starting in the byte range. |  |
| `Tuple utf8.codes(s)` | Returns an iterator, the string and `0`. Each step yields a byte position and its code point. |  |
| `Tuple utf8.len(s [, i [, j]])` | Returns the number of code points, or `nil` and the byte position of the first invalid sequence. |  |
| `number utf8.offset(s, n [, i])` | Returns the starting byte position of the requested code point, or `nil` if it is out of range. |  |

## Constants

| Signature | Description | Notes |
| --- | --- | --- |
| `string utf8.charpattern` | A string pattern that matches a single encoded character in valid UTF-8 text. |  |
