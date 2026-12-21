# LocalizationTable

A `LocalizationTable` is a database of translations.

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Contents | string | read and write | The stored text of the localization entries. |  |
| DevelopmentLanguage | string | read and write | The language tag stored with the table. It does not affect `GetString`. |  |
| Root | Object | read and write | The object that is being targeted for localization by this table. |  |

## Functions

`GetString` uses `en-US` and `pt-BR` as written. For other tags it uses the first two characters if they
are `en`, `ru`, `fr`, `de`, `it`, `ja` or `es`. All other tags select `en-US`. Matching is case-sensitive.

| Signature | Description | Notes |
| --- | --- | --- |
| `string GetString(string languageKey, string expressionKey)` | Looks up the expression in the selected language. Raises an error if the translation is missing. |  |

Inherited members are listed on [Instance](Instance.md).
