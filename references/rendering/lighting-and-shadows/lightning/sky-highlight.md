# Lightning: SkyHighlight, Light, Audio, EBus Request Bus Interface, StartEffect, SetStartOnActivate, GetStartOnActivate

<a id="source-skyhighlight"></a> <a id="source-light"></a> <a id="source-audio"></a> <a id="source-ebus-request-bus-interface"></a> <a id="source-starteffect"></a> <a id="source-setstartonactivate"></a> <a id="source-getstartonactivate"></a>

These are the sky highlight options on the **Lightning** component:

**Sky Highlight Entity**
(Optional) An entity carrying a **Sky Highlight** component that flashes light across the sky. Whatever you set on the **Sky Highlight** component is honored.

### Light

These are the light options on the **Lightning** component:

**Light Entity**
(Optional) An entity carrying a **Light** component that supplies the dynamic lightning. The **Light** component's settings stay the same, except its intensity and radius get adjusted.
(**[Point Light](../point-light/general-settings.md) is recommended)**

**Radius Variation**
Determines how much random shift is applied to the light's radius. See [SetLightRadiusVariation](get-speed-of-sound-scale.md) for details.

**Intensity Variation**
Determines how much random shift is applied to the light's intensity. See [SetLightIntensityVariation](get-speed-of-sound-scale.md) for details.

### Audio

These are the audio options on the **Lightning** component:

**Audio Entity**
An entity that already has the **[Audio Trigger](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-audio-trigger.md)** and **[Audio Proxy](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-audio-proxy.md)** components on it. Those components must be present for audio to play. Optionally, you can also attach an **[Audio Rtpc](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-audio-rtpc.md)** component. The audio components play sound based on how far away the listener is.

**Speed of Sound Scale**
Determines how long, in seconds, sound takes to reach the listener. See [SetSpeedOfSoundScale](set-sky-highlight-entity.md) for details.

### EBus Request Bus Interface

To talk to the other components in your game, call the request functions below over the EBus interface. This EBus lets you address an entity that carries an attached **Lightning** component. It is reachable both at game run time and during editing, from C++, Lua, and the **Script Canvas** editor.

To read more about the event bus (EBus) interface, refer to [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

### StartEffect

Turns the lightning effect on.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### SetStartOnActivate

Sets whether the lightning effect begins once the **Lightning** component activates.

**Note**
This function only matters at edit time.

**Parameters**
Type: Boolean

**Return**
None

**Scriptable**
Yes

### GetStartOnActivate

Yields `true` when the lightning effect is set to begin upon **Lightning** component activation.

**Parameters**
None

**Return**
Type: Boolean

**Scriptable**
Yes


Prerequisites: [owning Lightning context](component-properties.md).
