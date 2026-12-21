# RenderSettings

Stores rendering and display settings. Use `QualityLevel` to adjust rendering quality. Changing
`GraphicsMode` does not switch the graphics interface.

Inherits: [Instance](Instance.md)

Service

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AutoFRMLevel | int | read and write | The stored starting quality level for automatic frame rate management. |  |
| EagerBulkExecution | bool | read and write | Whether all scene updates will be given an unlimited budget, regardless of how computationally expensive it may be. |  |
| EditQualityLevel | QualityLevel | read and write | Selects graphics quality while editing. |  |
| EnableFRM | bool | read and write | The stored setting for automatic frame rate management. |  |
| ExportMergeByMaterial | bool | read and write | Whether exported parts with the same appearance share a material. |  |
| FrameRateManager | FramerateManagerMode | read and write | Specifies the behavior of the framerate manager. |  |
| GraphicsMode | GraphicsMode | read and write | The graphics mode shown in the editor's statistics. |  |
| MeshCacheSize | int | read and write | The size in bytes of the mesh cache. |  |
| QualityLevel | QualityLevel | read and write | The client uses this level when the page has no quality override. The renderer caps it at `21`. |  |
| ReloadAssets | bool | read and write | Whether to reload assets when their files change. |  |
| RenderCSGTrianglesDebug | bool | read and write | Whether a wireframe of polygons will be shown on all `PartOperation` objects. |  |
| Resolution | Resolution | read and write | The display size selected for rendering. |  |
| ShowBoundingBoxes | bool | read and write | Whether bounding boxes are rendered around each individual rendered entity in the scene. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `int GetMaxQualityLevel()` | Returns `22`. |  |

Inherited members are listed on [Instance](Instance.md).
