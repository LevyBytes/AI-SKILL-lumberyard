# Synchronizing Animation Graphs Example

<a id="source-3-add-a-parameter-to-the-secondary-graph"></a> <a id="source-add-parameter-conditions-to-the-secondary-graph"></a> <a id="source-4-add-a-parameter-and-parameter-conditions-to-the-primary-graph"></a>

Now you're set to add a parameter to the secondary graph for receiving the parameter change event from the primary graph. With the parameter added, attach parameter conditions that dictate the point at which one motion gives way to the next.

**To add a parameter to the secondary graph to receive the change event from the primary graph**

1. On the **Parameters** tab for the secondary animation graph, click the plus (**+**) icon, and choose **Add parameter**.
`Illustration: Choose Add parameter in Animation Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-6.png)`

1. In the **Create Parameter** dialog box, for **Value type**, choose the data type that you want to use for the parameter. This example uses the **Boolean (checkbox)** value type because the gun trigger is either on or off.
`Illustration: Choose a value type for the parameter. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-7.png)`

1. For **Name**, enter a name for the parameter. This example uses `gunTrigger`.
`Illustration: Enter a parameter name. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-8.png)`

1. Click **Create**. The **Parameters** list shows the parameter that you created.
`Illustration: Parameter added to the animation graph. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-9.png)`

### Add Parameter Conditions to the Secondary Graph

Here you place parameter conditions on the transition lines that dictate when the animation switches. For this example, the conditions track whether the gun trigger has been pulled.

**To add parameter conditions to the secondary graph**

1. Click the transition line from the **BindPose0** node to the **Motion0** node. Then, in the **Attributes** pane, click **Add condition**, and choose **Parameter Condition**.
`Illustration: Select the transition line to add a parameter condition. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-10.png)`

1. Click **Select parameter**.
`Illustration: Click Select parameter. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-11.png)`

1. In the **Parameter Selection Window**, choose the parameter that you just created, and click **OK**.
`Illustration: Choose a parameter for the parameter condition. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-12.png)`

Over in the **Attributes** pane, a **Parameter Condition** section now lists the parameter you added. A small round node on the transition line marks that the line carries a parameter condition.
`Illustration: Small round node indicating a parameter condition. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-13.png)`

1. For **Test Function**, use the default value of **param > testValue**. In this example, this means that if the trigger receives a value greater than 0, the gun fires.
`Illustration: Specifying a test function for the parameter condition. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-14.png)`

1. For **Test Value**, keep the default value of 0.0.

1. Click the transition line from the **Motion0** node to the **BindPose0** node. Then, in the **Attributes** pane, click **Add condition**, and choose **Parameter Condition**.
`Illustration: Select the opposite transition line to add another parameter condition. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-15.png)`

1. Click **Select parameter**.

1. In the **Parameter Selection Window**, choose the parameter that you are using. The example uses the `gunTrigger` parameter.

1. For **Test Function**, use the default value of **param == testValue**. In this example, this means that if the trigger value is equal to zero, the motion transitions back to idle, and the gun no longer fires.

1. For **Test Value**, keep the default value of 0.0.

With that, the secondary animation graph stands ready to take in signals from the primary graph.

### 4. Add a Parameter and Parameter Conditions to the Primary Graph

Adding a parameter and its parameter conditions to the primary graph mirrors what you did on the secondary graph. On top of that, though, you also attach secondary ("servant") parameter actions to the primary graph. Those actions tell the secondary graph to echo the primary graph's animations.

**To add a parameter to the primary graph**

1. On the **Parameters** tab, click the plus (**+**) icon, and choose **Add parameter**.
`Illustration: Adding a parameter to the primary graph. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-16.png)`

1. In the **Create Parameter** dialog box, for **Value type**, choose the data type that you want to use for the parameter. This example uses the **Boolean (checkbox)** value type because the gun trigger is either on or off.
`Illustration: Choosing a value type for the parameter. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-17.png)`

1. For **Name**, enter a name for the parameter. This example uses `shoot`.
`Illustration: Enter a name for the parameter for the primary graph. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-18.png)`

1. Click **Create**.


Prerequisites: [owning Synchronizing Animation Graphs Example context](add-required-components.md).
