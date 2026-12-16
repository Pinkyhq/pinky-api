# LocalizationTable

A `LocalizationTable` is a database of translations.

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Contents | string | read and write | The stored text of the localization entries. |  |
| DevelopmentLanguage | string | read and write | The default language tag used for text lookup. |  |
| Root | Object | read and write | The object that is being targeted for localization by this table. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `string GetString(string languageKey, string expressionKey)` | Returns a translation based on the specified language and key. |  |

Inherited members are listed on [Instance](Instance.md).
