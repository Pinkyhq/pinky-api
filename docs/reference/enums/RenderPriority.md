# RenderPriority

Standard priorities for callbacks bound with `RunService.BindToRenderStep`.

| Item | Value | Description |
| --- | --- | --- |
| First | 0 | Runs before the other standard priorities. |
| Input | 100 | Processes input before camera updates. |
| Camera | 200 | Updates the camera after input processing. |
| Character | 300 | Updates the character after camera processing. |
| Last | 2000 | Runs after the other standard priorities. |
