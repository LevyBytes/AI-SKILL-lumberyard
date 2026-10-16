# Audio Attribute: Audio Attribute

<a id="source-audio-attribute"></a> <a id="source-audio-attribute-1"></a>

The **Audio** attribute is where you set which sounds the particle system plays and at what moments.

**Audio Attribute Parameters for CPU Emitters**

| Name | Description |
| --- | --- |
| Start Trigger | Picks the start trigger sound asset that plays with the emitter. |
| Stop Trigger | Picks the stop trigger sound asset that plays with the emitter. |
| Sound FXParam | Feeds the modulate value into the sound. What it does hinges on how you set up the particlefx parameter for that individual sound, so depending on the sound it might change volume, pitch, or other attributes. A Random value plus a Strength Over Emitter Lifetime curve are available. Valid values: `0+`Default value: `1` |
| Sound Control Time |  |
