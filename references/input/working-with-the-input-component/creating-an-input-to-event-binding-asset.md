# Working with the Input Component

<a id="source-working-with-the-input-component"></a> <a id="source-working-with-the-input-component-1"></a> <a id="source-creating-an-input-to-event-binding-asset"></a> <a id="source-creating-input-event-groups"></a> <a id="source-creating-event-generators"></a> <a id="source-mapping-input-events-to-gameplay-actions"></a> <a id="source-using-a-script-canvas-graph-for-input"></a>

For an **Input** component, you can author an `.inputbindings` file and define the input values and events within it.

**Topics**
+ [Creating an Input to Event Binding Asset](creating-an-input-to-event-binding-asset.md)
+ [Creating Input Event Groups](creating-an-input-to-event-binding-asset.md)
+ [Creating Event Generators](creating-an-input-to-event-binding-asset.md)
+ [Mapping Input Events to Gameplay Actions](creating-an-input-to-event-binding-asset.md)
+ [Testing Your Input Events](using-a-lua-script-for-input.md)

### Creating an Input to Event Binding Asset

Use these steps to author an `.inputbindings` file.

**To create an input to event binding asset**

1. [Create](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md) an entity.

1. In the **Perspective** viewport, select the entity.

1. In the **Entity Inspector**, click **Add Component**, and add the **Input** component.

1. In the [**Entity Inspector**](../../components/entity-inspector.md), under **Input**, click the Input Bindings Editor icon to open the **Asset Editor**.

1. In the **Asset Editor**, choose **File**, **New**, **Input Bindings**.

1. Type a name for the `.inputbindings` file and click **Save**.

### Creating Input Event Groups

Once your `.inputbindings` file exists, you can add input event groups for the various actions.

**To add an input event group**

1. In the **Asset Editor**, for your `.inputbindings` file, click the **+** icon.

1. For **Event Name**, type a name for your event, such as *Action*.

### Creating Event Generators

With your input event group created, you can now attach event generators to it. An event generator is a handler that raises the named event. A pressed key, a held mouse button, or a sequence of game controller actions, for instance, produces the named event.

**To add an event generator to your input event group**

1. In the **Asset Editor**, for your input event group, next to **Event Generators**, click the **+** icon.

1. In the **Class to create** window, select **Input**, and click **OK**.

1. Make your changes to the event generator. Every event generator carries a set of properties you can tailor.
**Event Generator Properties**
(see the AWS documentation for the full property list)
**Example**

The `.inputbindings` file below sets a keyboard as the device type and the spacebar as the input name.

1. Save your `.inputbindings` file.

1. In the **Entity Inspector**, in the **Input** component, for **Input to event binding**, click the browse (**…**) icon and select your `.inputbindings` file.

### Mapping Input Events to Gameplay Actions

Once you've authored an `.inputbindings` file and defined your input events, a Script Canvas graph or a Lua script can tie those input events to gameplay actions. Build your graph visually with the **Script Canvas** editor, or write your own scripts in the Lua Editor (Lua IDE).

### Using a Script Canvas Graph for Input

A Script Canvas graph can be built to map onto your input events. For more information, see [Creating Gameplay with Script Canvas](../../scripting/script-canvas/creating-gameplay-with-script-canvas.md).

**To use a Script Canvas graph for input**

1. In the **Perspective** viewport, select the entity.

1. In the **Entity Inspector**, click **Add Component** and add the **[Script Canvas](../../scripting/script-canvas/script-canvas.md)** component.

1. In the **Script Canvas** component, for **Script Canvas Asset**, specify a Script Canvas graph like the following.
**Example Script Canvas Graph**

In the graph below, the **Input Handler** node ties the **Event Name** `Action` to the `.inputbindings` file.
