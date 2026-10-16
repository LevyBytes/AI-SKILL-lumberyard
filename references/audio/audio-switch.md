# Audio Switch: Audio Switch, Audio Switch Properties, EBus Request Bus Interface, SetState, SetSwitchState

<a id="source-audio-switch"></a> <a id="source-audio-switch-1"></a> <a id="source-audio-switch-properties"></a> <a id="source-ebus-request-bus-interface-4"></a> <a id="source-setstate"></a> <a id="source-setswitchstate"></a>

The **Audio Switch** component delivers basic [Audio Translation Layer (ATL)](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/audio-default-controls.md) switch functionality. Through switches (and switch states), you can express an entity's state. The audio middleware reads those states, alters how sounds behave, and plays whatever sounds fit.

### Audio Switch Properties

The Audio Switch component has the following properties:

**Default Switch**
Type the name of the audio switch to default to. Any audio switch can be tied to the entity.

**Default State**
Type the name of the audio switch state to default to. Assign the state to the switch in the [Audio Controls Editor](audio-translation-layer.md). When this component activates, the default switch gets set to the default state.

### EBus Request Bus Interface

Use the following request functions with the EBus interface to communicate with other components of your game.

For more information about using the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](../components/ebus/working-with-the-event-bus-ebus-system.md).

### SetState

Sets the specified state of the default switch.

**Parameters**
`stateName` – Name of the state to set

**Return**
None

**Scriptable**
Yes

### SetSwitchState

Sets a specified switch to a specified state.

**Parameters**
`switchName` – Name of the switch to set
`stateName` – Name of the state to set

**Return**
None

**Scriptable**
Yes
