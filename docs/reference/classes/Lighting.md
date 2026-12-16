# Lighting

Controls global lighting in the game.

Inherits: [Instance](Instance.md)

Service · Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Ambient | Color3 | read and write | The lighting hue applied to areas that are occluded from the sky, such as indoor areas. |  |
| Brightness | float | read and write | The intensity of illumination in the place. |  |
| ClockTime | float | read and write | A numerical representation (in hours) of the current time of day used by `Lighting`. |  |
| ColorShift_Bottom | Color3 | read and write | The hue represented in light reflected in the opposite surfaces to those facing the sun or moon. |  |
| ColorShift_Top | Color3 | read and write | The hue represented in light reflected from surfaces facing the sun or moon. |  |
| FogColor | Color3 | read and write | A `Color3` value giving the hue of `Lighting` fog. |  |
| FogEnd | float | read and write | The depth from the `Workspace.CurrentCamera`, in studs, at which fog will be completely opaque. |  |
| FogStart | float | read and write | The depth from the `Workspace.CurrentCamera`, in studs, at which fog begins to show. |  |
| GeographicLatitude | float | read and write | The geographic latitude, in degrees, of the scene, influencing the result of `Lighting` time on the position of the sun and moon. |  |
| GlobalShadows | bool | read and write | Toggles voxel-based dynamic lighting for the place. |  |
| OutdoorAmbient | Color3 | read and write | The lighting hue applied to outdoor areas. |  |
| Outlines | bool | read and write | Determines whether outlines are enabled or disabled in a place. |  |
| ShadowColor | Color3 | read and write | The color setting for character shadows. | Deprecated |
| TimeOfDay | string | read and write | A 24-hour string representation of the current time of day used by `Lighting`. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `double GetMinutesAfterMidnight()` | Returns the number of minutes that have passed after midnight for the purposes of lighting. |  |
| `Vector3 GetMoonDirection()` | Returns a `Vector3` representing the direction of the moon. |  |
| `float GetMoonPhase()` | Returns the moon's current phase. |  |
| `Vector3 GetSunDirection()` | Returns a `Vector3` representing the direction of the sun. |  |
| `void SetMinutesAfterMidnight(double minutes)` | Sets `Lighting.TimeOfDay` and `Lighting.ClockTime` to the given number of minutes after midnight. |  |
| `double getMinutesAfterMidnight()` | Another name for `GetMinutesAfterMidnight`. | Deprecated: use GetMinutesAfterMidnight |
| `void setMinutesAfterMidnight(double minutes)` | Another name for `SetMinutesAfterMidnight`. | Deprecated: use SetMinutesAfterMidnight |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event LightingChanged(bool skyboxChanged)` | Fires when a lighting property changes or a `Sky` is added or removed. |  |

Inherited members are listed on [Instance](Instance.md).
