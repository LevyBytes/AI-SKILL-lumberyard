# Synchronizing Animation Graphs Example

<a id="source-add-parameter-conditions-to-the-primary-graph"></a> <a id="source-5-add-servant-parameter-actions-to-the-primary-graph"></a> <a id="source-6-synchronize-the-primary-and-secondary-graphs"></a>

You now place parameter conditions on the primary graph's transition lines, just as you did over on the secondary graph.

**To add parameter conditions to the primary graph**

1. Click the transition line from the **Motion1** node to the **Motion0** node. Then, in the **Attributes** pane, click **Add condition**, and choose **Parameter Condition**.
`Illustration: Click the transition line to add a parameter condition. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-19.png)`

1. Click **Select parameter**.

1. In the **Parameter Selection Window**, choose the parameter that you just created. This example uses `shoot`.
`Illustration: Choose a parameter for the parameter condition. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-20.png)`

1. For **Test Function**, use the default value of **param > testValue**.

1. For **Test Value**, use the default value of **0.0**.

1. Click the transition line from the **Motion0** node to the **Motion1** node. Then, in the **Attributes** pane, click **Add condition**, and choose **Parameter Condition**.
`Illustration: Add a parameter condition to the other transition line. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-21.png)`

1. Click **Select parameter**.

1. In the **Parameter Selection Window**, choose the parameter that you are using. The example uses `shoot`.

1. For **Test Function**, use the default value of **param == testValue**.

1. For **Test Value**, use the default value of **0.0**.

### 5. Add Servant Parameter Actions to the Primary Graph

You're now set to attach secondary ("servant") parameter actions onto the primary graph. To keep the two graphs in sync, a script makes use of these actions.

**To add a servant parameter action to the primary graph**

1. In Animation Editor, click to select the first transition line again. This example selects the line from the `jack_idle` node **Motion1** to the `jack_shoot` node **Motion0**.
`Illustration: Click the transition line to add a servant parameter action. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-22.png)`

1. In the **Attributes** pane for the primary graph, click **Add action**, **Servant Parameter Action**.
`Illustration: Click Add action, Servant Parameter Action. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-23.png)`

1. For **Servant Parameter Action**, in the **Trigger Mode** box, keep the default **On Enter**. **On Enter** specifies that the action is triggered when the state or transition is entered.
`Illustration: Use On Enter for Trigger Mode. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-24.png)`

1. In the **Servant anim graph** box, click **Browse** (**...**) and choose the secondary animation graph that has the parameter that you want to use. This example chooses a secondary animation graph called **syncFeature_Gun**.

1. Click **Select parameter** to choose a parameter from the secondary animation graph that you just chose. This example chooses the **gunTrigger** parameter.
`Illustration: Click Select parameter. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-25.png)`
`Illustration: Choose a parameter for the servant parameter action. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-12.png)`

A small square node on the transition line marks that the line carries a parameter action. The small round node beside it stands for the parameter condition you set up earlier.
`Illustration: Small square node indicating a parameter action. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-26.png)`

1. For **Trigger value**, specify the value to emit when the action is triggered. Because **Trigger value** is treated as a single float, you can use it for float, Boolean, and integer parameters. This example specifies `1.0`, which is the value when the gun fires.
`Illustration: Specify a trigger value. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-27.png)`

1. Click the line from **Motion0** to **Motion1** and repeat the steps to add a servant parameter action to the remaining transition line.

1. In the **Trigger value** box, specify a different value. The example specifies a trigger value of `0.0`, which is the value when the gun is idle.

With the animation graphs now in place, you can move on to the next steps: capturing user input and authoring Lua scripts that synchronize the graphs.

### 6. Synchronize the Primary and Secondary Graphs

Bringing the primary and secondary graphs into sync breaks down into these steps:

1. Getting keyboard input from the player.

1. Placing a Lua script component and Lua script on the secondary entity.

1. Placing a Lua script component and Lua script on the primary entity.

The Lua scripts keep the two graphs synchronized by handling animation graph events within Lumberyard's [Event Bus (EBus)](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md) system.


Prerequisites: [owning Synchronizing Animation Graphs Example context](add-required-components.md).
