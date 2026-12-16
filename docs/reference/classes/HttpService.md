# HttpService

Provides functions for HTTP requests, JSON conversion, and URL encoding.

Inherits: [Instance](Instance.md)

Service · Not creatable

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `string GenerateGUID(bool wrapInCurlyBraces)` | Generates a UUID/GUID random string, optionally with curly braces. |  |
| `string GetAsync(string url, bool nocache, Variant headers)` | Requests data from a URL using HTTP GET. | [Not on Playbay yet](../../guide/services.md); Yields |
| `Variant JSONDecode(string input)` | Converts JSON text into a script value. |  |
| `string JSONEncode(Variant input)` | Converts a script value into JSON text. |  |
| `string PostAsync(string url, string data, HttpContentType content_type, bool compress, Variant headers)` | Requests delivery of data to a URL using HTTP POST. | [Not on Playbay yet](../../guide/services.md); Yields |
| `string UrlEncode(string input)` | Escapes special characters in text for use in a URL. |  |

Inherited members are listed on [Instance](Instance.md).
