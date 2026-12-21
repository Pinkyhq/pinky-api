# CompressorSoundEffect

Adjusts the dynamic range of audio.

Inherits: [SoundEffect](SoundEffect.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Attack | float | read and write | The time the effect takes to become active after its `CompressorSoundEffect.Threshold` has been reached. |  |
| GainMakeup | float | read and write | The overall amplification applied to the effect's `Sound` or `SoundGroup` after attenuation of sounds above the threshold. |  |
| Ratio | float | read and write | The ratio of input level change to output level change above the threshold. |  |
| Release | float | read and write | The time the effect takes to become inactive after its sound is below the `CompressorSoundEffect.Threshold`. |  |
| SideChain | Object | read and write | Selects another audio source whose level controls how much this signal is reduced. |  |
| Threshold | float | read and write | Volume level at which point the compressor applies its effect. |  |

Inherited members are listed on [SoundEffect](SoundEffect.md), [Instance](Instance.md).
