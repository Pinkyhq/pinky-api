# RenderSettings

Holds rendering quality, performance, and display settings.

Inherits: [Instance](Instance.md)

Service

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AutoFRMLevel | int | read and write | Sets the starting quality level of the framerate manager. |  |
| EagerBulkExecution | bool | read and write | Whether all scene updates will be given an unlimited budget, regardless of how computationally expensive it may be. |  |
| EditQualityLevel | QualityLevel | read and write | Selects graphics quality while editing. |  |
| EnableFRM | bool | read and write | Toggles the enabled state of the framerate manager. |  |
| ExportMergeByMaterial | bool | read and write | Whether exported parts with the same appearance share a material. |  |
| FrameRateManager | FramerateManagerMode | read and write | Specifies the behavior of the framerate manager. |  |
| GraphicsMode | GraphicsMode | read and write | Selects the graphics interface to use at startup. |  |
| MeshCacheSize | int | read and write | The size in bytes of the mesh cache. |  |
| QualityLevel | QualityLevel | read and write | Controls rendering quality. |  |
| ReloadAssets | bool | read and write | Whether to reload assets when their files change. |  |
| RenderCSGTrianglesDebug | bool | read and write | Whether a wireframe of polygons will be shown on all `PartOperation` objects. |  |
| Resolution | Resolution | read and write | The display size selected for rendering. |  |
| ShowBoundingBoxes | bool | read and write | Whether bounding boxes are rendered around each individual rendered entity in the scene. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `int GetMaxQualityLevel()` | Returns the maximum quality level. |  |

Inherited members are listed on [Instance](Instance.md).
