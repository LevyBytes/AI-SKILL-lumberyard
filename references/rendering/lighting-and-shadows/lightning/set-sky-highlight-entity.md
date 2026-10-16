# Lightning: SetSkyHighlightEntity, GetSkyHighlightEntity, SetAudioEntity, GetAudioEntity, SetSpeedOfSoundScale

<a id="source-setskyhighlightentity"></a> <a id="source-getskyhighlightentity"></a> <a id="source-setaudioentity"></a> <a id="source-getaudioentity"></a> <a id="source-setspeedofsoundscale"></a>

Assigns the entity that holds the **Sky Highlight** component for this effect.

That entity gets destroyed once the effect ends.

**Parameters**
None

**Return**
Type: `AZ::EntityId`

**Scriptable**
Yes

### GetSkyHighlightEntity

Yields the entity that holds the **Sky Highlight** component.

**Parameters**
None

**Return**
Type: `AZ::EntityId`

**Scriptable**
Yes

### SetAudioEntity

Assigns the entity that holds the audio component for this effect.

For audio to play, the entity needs the **[Audio Trigger](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-audio-trigger.md)** and **[Audio Proxy](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-audio-proxy.md)** components, plus an optional **[Audio Rtpc](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-audio-rtpc.md)** component. With an audio component absent, the lightning effect might behave unexpectedly.

That entity gets destroyed once the effect ends.

**Parameters**
Type: `AZ::EntityId`

**Return**
None

**Scriptable**
Yes

### GetAudioEntity

Yields the entity that holds the audio component.

**Parameters**
None

**Return**
Type: `AZ::EntityId`

**Scriptable**
Yes

### SetSpeedOfSoundScale

Assigns the speed-of-sound scale for this effect. Reach for this parameter when you want the audio to arrive sooner or later but would rather not relocate the lightning effect.

**Note**
Sound moves at 340.29 meters per second. Setting this to `0.5` cuts the travel time of this effect's sound to the player in half.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes


Prerequisites: [owning Lightning context](component-properties.md).
