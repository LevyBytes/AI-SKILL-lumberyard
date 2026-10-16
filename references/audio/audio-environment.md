# Audio Environment: Audio Environment, Audio Environment Properties, EBus Request Bus Interface, SetAmount, SetEnvironmentAmount

<a id="source-audio-environment"></a> <a id="source-audio-environment-1"></a> <a id="source-audio-environment-properties"></a> <a id="source-ebus-request-bus-interface"></a> <a id="source-setamount"></a> <a id="source-setenvironmentamount"></a>

The **Audio Environment** component opens up the [Audio Translation Layer (ATL)](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/audio-default-controls.md) environment features. Environments serve to apply environmental effects such as reverb or echo.

### Audio Environment Properties

The **Audio Environment** component has the following property:

**Default Environment**
Type the name of the audio environment to fall back on by default when setting amounts.

### EBus Request Bus Interface

Use the following request functions with the EBus interface to communicate with other components of your game.

For more information about using the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](../components/ebus/working-with-the-event-bus-ebus-system.md).

### SetAmount

Applies the given environmental **'send'** amount to the default environment, when one is set.

**Parameters**
`amount` – Float value of the amount to set

**Return**
None

**Scriptable**
Yes

### SetEnvironmentAmount

Applies the given environmental **'send'** amount to whichever environment you name.

**Parameters**
`environmentName` – Name of ATL Environment to set an amount on
`amount` – Float value of the amount to set

**Return**
None

**Scriptable**
Yes
