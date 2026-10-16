# Audio Rtpc: Audio Rtpc, Audio RTPC Component Properties, EBus Request Bus Interface, SetValue, SetRtpcValue

<a id="source-audio-rtpc"></a> <a id="source-audio-rtpc-1"></a> <a id="source-audio-rtpc-component-properties"></a> <a id="source-ebus-request-bus-interface-3"></a> <a id="source-setvalue"></a> <a id="source-setrtpcvalue"></a>

The **Audio RTPC** component delivers basic [Real-Time Parameter Control (RTPC)](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/audio-default-controls.md) functionality. An RTPC is a named variable that the audio system can read in any number of ways. It lets game developers push a value from the game at run time so sounds can be tweaked in real time.

### Audio RTPC Component Properties

The **Audio RTPC** component has the following property:

**Default Rtpc**
Type the name of the audio RTPC to default to. You can tie any RTPC name to the entity, usually one intended to influence a specific trigger.

### EBus Request Bus Interface

Use the following request functions with the EBus interface to communicate with other components of your game.

For more information about using the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](../components/ebus/working-with-the-event-bus-ebus-system.md).

### SetValue

Sets the value of the default RTPC.

**Parameters**
`value` – Float value of the RTPC

**Return**
None

**Scriptable**
Yes

### SetRtpcValue

Sets the value of the specified RTPC.

**Parameters**
`rtpcName` – Name of the RTPC to set
`value` – Float value to set

**Return**
None

**Scriptable**
Yes
