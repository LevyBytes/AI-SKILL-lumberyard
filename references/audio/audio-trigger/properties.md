# Audio Trigger: Audio Trigger, Audio Trigger Properties, EBus Request Bus Interface, Play, Stop, ExecuteTrigger, KillTrigger

<a id="source-audio-trigger"></a> <a id="source-audio-trigger-1"></a> <a id="source-audio-trigger-properties"></a> <a id="source-ebus-request-bus-interface"></a> <a id="source-play"></a> <a id="source-stop"></a> <a id="source-executetrigger"></a> <a id="source-killtrigger"></a>

The **Audio Trigger** component delivers basic play and stop features, letting you wire up [Audio Translation Layer (ATL)](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/audio-default-controls.md) play and stop triggers that fire on demand. With an audio trigger you can also let the player start or stop audio triggers on entities by name.

### Audio Trigger Properties

The Audio Trigger component has the following properties.

**Default 'play' Trigger**
Type the name of the audio trigger this component fires when **'play'** is called. Change this property to point at a different default audio trigger.

**Default 'stop' Trigger**
Type the name of the audio trigger this component fires when **'stop'** is called. Any trigger works here; a **'stop'** trigger isn't required to stop audio, but pairing the two is good practice. Leave this blank and the **'stop'** trigger simply ends whatever audio trigger you set for **'play'**.

**Obstruction Type**
Pick an option for the raycasts used to calculate obstruction and occlusion.
+ **Ignore**
+ **SingleRay**
+ **MultiRay**

**Play immediately**
Tick this option to fire the audio **'play'** trigger as soon as the component activates.

### EBus Request Bus Interface

Use the following request functions with the EBus interface to communicate with other components of your game.

For more information about using the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](../../components/ebus/working-with-the-event-bus-ebus-system.md).

### Play

Runs the default **'play'** trigger, if set.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### Stop

Runs the default **'stop'** trigger, if set. If no **'stop'** trigger is set, ends the default **'play'** trigger.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### ExecuteTrigger

Runs the specified audio trigger.

**Parameters**
`triggerName` – Name of the audio trigger to run.

**Return**
None

**Scriptable**
Yes

### KillTrigger

Cancels the specified audio trigger.

**Parameters**
`triggerName` – Name of the audio trigger to cancel.

**Return**
None

**Scriptable**
Yes
