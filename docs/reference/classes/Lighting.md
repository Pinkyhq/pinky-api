# Lighting

Inherits: [Instance](Instance.md)

Service · Not creatable

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| Ambient | Color3 | read and write |  |
| Brightness | float | read and write |  |
| ClockTime | float | read and write |  |
| ColorShift_Bottom | Color3 | read and write |  |
| ColorShift_Top | Color3 | read and write |  |
| FogColor | Color3 | read and write |  |
| FogEnd | float | read and write |  |
| FogStart | float | read and write |  |
| GeographicLatitude | float | read and write |  |
| GlobalShadows | bool | read and write |  |
| OutdoorAmbient | Color3 | read and write |  |
| Outlines | bool | read and write |  |
| ShadowColor | Color3 | read and write | Deprecated |
| TimeOfDay | string | read and write |  |

## Functions

| Signature | Notes |
| --- | --- |
| `double GetMinutesAfterMidnight()` |  |
| `Vector3 GetMoonDirection()` |  |
| `float GetMoonPhase()` |  |
| `Vector3 GetSunDirection()` |  |
| `void SetMinutesAfterMidnight(double minutes)` |  |
| `double getMinutesAfterMidnight()` | Deprecated: use GetMinutesAfterMidnight |
| `void setMinutesAfterMidnight(double minutes)` | Deprecated: use SetMinutesAfterMidnight |

## Events

| Signature | Notes |
| --- | --- |
| `event LightingChanged(bool skyboxChanged)` |  |

Inherited members are listed on [Instance](Instance.md).
