# Audio Listener

<a id="source-audio-listener"></a> <a id="source-audio-listener-1"></a> <a id="source-audio-listener-properties"></a> <a id="source-using-the-audio-listener-component"></a> <a id="source-ebus-request-bus-interface-1"></a> <a id="source-setrotationentity"></a> <a id="source-setpositionentity"></a> <a id="source-setfulltransformentity"></a>

The **Audio Listener** component lets you drop a virtual microphone into the environment. An audio listener serves as the sink for sound sources across the virtual world, and 3D audio rendering happens relative to the listener's world transform. Its position and rotation can each be set on their own.

### Audio Listener Properties

The **Audio Listener** component has the following properties:

**Rotation Entity**
Point this property at an entity whose transform supplies the rotational part the audio listener takes on. With no value given, the current entity is used.

**Position Entity**
Point this property at an entity whose transform supplies the positional part the audio listener takes on. With no value given, the current entity is used.

**Fixed Offset**
Point this property at an entity whose transform supplies the offset part the audio listener takes on. With no value given, the current entity is used.

**Listener Enabled**
Sets the listener's starting state.

### Using the Audio Listener Component

A game supports just one audio listener. You can attach the **Audio Listener** component to whichever entity holds the game camera.

**To set up the Audio Listener component**

1. In Lumberyard Editor, right-click your level's viewport and click **Create new component entity**.

1. Click **Tools**, **Entity Inspector**. Confirm that your new component entity is selected in the viewport.

1. In the **Entity Inspector**, click **Add Component**, **Audio**, **Audio Listener**.

### EBus Request Bus Interface

Use the following request functions with the EBus interface to communicate with other components of your game.

For more information about using the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](../components/ebus/working-with-the-event-bus-ebus-system.md).

### SetRotationEntity

Specify the entity with the rotational part of the transform that the audio listener will adopt.

**Parameters**
`entityId` – Entity to use for the rotational part of the transform

**Return**
None

**Scriptable**
Yes

### SetPositionEntity

Specify the entity with the positional part of the transform that the audio listener will adopt.

**Parameters**
`entityId` – Entity to use for the positional part of the transform

**Return**
None

**Scriptable**
Yes

### SetFullTransformEntity

Specify the entity with the full transform that the audio listener will adopt.

**Parameters**
`entityId` – Entity to use for the transform

**Return**
None

**Scriptable**
No
