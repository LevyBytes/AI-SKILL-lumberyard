# Sky Highlight: Sky Highlight, Sky Highlight Component Properties, EBus Request Bus Interface, Enable

<a id="source-sky-highlight"></a> <a id="source-sky-highlight-1"></a> <a id="source-sky-highlight-component-properties"></a> <a id="source-ebus-request-bus-interface-1"></a> <a id="source-enable"></a>

****

| --- |
| This is a [preview] feature whose behavior may still change. |

The **Sky Highlight** component produces big flashes of light across the sky. Pair it with the **[Lightning](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-lightning.md)** component to mimic the sky brightening when a lightning bolt strikes.

The **Sky Highlight** component is only available once the Lightning Arc gem is enabled. For more information, see [Lightning Arc Gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-lightning-arc.md).

**Note**
Although a level can hold several **Sky Highlight** components on its entities, only one of them is used at a time. Whichever **Sky Highlight** component activates last wins, and that is the one Lumberyard renders.

**Example**
Below is a sky highlight effect off in the distance.

Illustration: Add the Sky Highlight component to your entity to enable flashes of light in the sky, such lightning. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).

**Contents**
+ [Sky Highlight Component Properties](component-properties.md)
+ [EBus Request Bus Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-highlight.md#component-sky-highlight-ebus-request)
  + [Enable](component-properties.md)
  + [Disable](disable.md)
  + [Toggle](disable.md)
  + [IsEnabled](disable.md)
  + [SetColor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-highlight.md#sky-highlight-ebus-set-color)
  + [GetColor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-highlight.md#sky-highlight-ebus-get-color)
  + [SetColorMultiplier](set-color-multiplier.md)
  + [GetColorMultiplier](set-color-multiplier.md)
  + [SetVerticalOffset](set-color-multiplier.md)
  + [GetVerticalOffset](set-color-multiplier.md)
  + [SetSize](set-color-multiplier.md)
  + [GetSize](set-color-multiplier.md)
  + [Notification Bus Example Script](notification-bus-example-script.md)

### Sky Highlight Component Properties

**Enabled**
The sky highlight effect draws as soon as the entity activates.
Default value: `True`

**Color**
The sky highlight effect's color, which defaults to a pale blue.
Default value: `204`, `204`, `255`

**Color Multiplier**
A multiplier applied to the color. Use it to tune the color's intensity at run time.
Default value: `1`
Valid values: `0` to `100`

**Vertical Offset**
Shifts the height at which the sky highlight renders. Set a value to draw the sky highlight above or below the entity's transform.
Default value: `0`
Valid values: `0` to `100`

**Size**
The sky highlight effect's size.
Default value: `10`
Valid values: `0` to `100`

### EBus Request Bus Interface

This EBus lets you talk to an entity that has a **Sky Highlight** component attached. It is available both at game run time and during editing, and you can reach it from C++, Lua, and the **Script Canvas** editor.

For more information about using the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

### Enable

Turns the sky highlight effect on.

**Parameters**
None

**Return**
None

**Scriptable**
Yes
