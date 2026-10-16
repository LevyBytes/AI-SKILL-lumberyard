# Area Light: Animation, EBus Request Bus Interface, SetLightState, TurnOnLight, TurnOffLight, ToggleLight, EBus Notification Bus Interface

<a id="source-animation"></a> <a id="source-ebus-request-bus-interface"></a> <a id="source-setlightstate"></a> <a id="source-turnonlight"></a> <a id="source-turnofflight"></a> <a id="source-togglelight"></a> <a id="source-ebus-notification-bus-interface"></a>

See the following animation settings:

**Style**
Type a number to pick a preset light animation curve, defined in the `Light.cfx` file, to play. Valid values run **0** to **48**. Values **40** through **48** are also available for testing and debugging.

**Speed**
A multiple of the base animation rate. A value of **2.0**, for example, runs an animation at double speed.

**Phase**
Where the animation starts, from **0** to **1**. A value of **0.1** begins 10% of the way in. You can use this, for instance, to keep lights that share a scene and the same animation from animating in lockstep.

### EBus Request Bus Interface

Use the following request functions with the EBus interface to communicate with other components of your game.

For more information about using the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

### SetLightState

Turns the light on or off.

**Parameters**
`On` or `Off`

**Return**
None

**Scriptable**
Yes

### TurnOnLight

Turns the light on.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### TurnOffLight

Turns off the light.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### ToggleLight

Toggles the light state from on to off, or off to on.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### EBus Notification Bus Interface

Use the following notification functions with the EBus interface to communicate with other components of your game.

For more information, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).


Prerequisites: [owning Area Light context](general-settings.md).
