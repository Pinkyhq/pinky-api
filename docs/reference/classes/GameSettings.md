# GameSettings

Stores preferences for chat, input, audio and video capture. The recording control checks
`VideoCaptureEnabled`. Chat history and bubble settings do not change the built-in chat interface.

Inherits: [Instance](Instance.md)

Service

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AdditionalCoreIncludeDirs | string | read and write | Additional directories to search for built-in scripts. |  |
| BubbleChatLifetime | float | read and write | How long a chat bubble stays visible. |  |
| BubbleChatMaxBubbles | int | read and write | The maximum number of chat bubbles to display. |  |
| ChatHistory | int | read and write | The amount of chat history to retain. |  |
| ChatScrollLength | int | read and write | The length of the scrolling chat log. |  |
| CollisionSoundEnabled | bool | read and write | Whether collisions can produce sounds. | Deprecated |
| CollisionSoundVolume | float | read and write | The volume of collision sounds. | Deprecated |
| HardwareMouse | bool | read and write | Whether to use a hardware mouse cursor. |  |
| MaxCollisionSounds | int | read and write | The maximum number of concurrent collision sounds. | Deprecated |
| OverrideStarterScript | string | read and write | The override for the startup script. | Does nothing |
| ReportAbuseChatHistory | int | read and write | The amount of chat history to include in an abuse report. |  |
| SoftwareSound | bool | read and write | Whether to use software sound processing. |  |
| SoundEnabled | bool | read and write | The stored audio preference. Changing it does not mute the game. |  |
| VideoCaptureEnabled | bool | read and write | Whether the recording control can start or stop a recording. |  |
| VideoQuality | VideoQualitySettings | read and write | The quality setting for recorded video. |  |

Inherited members are listed on [Instance](Instance.md).
