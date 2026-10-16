# Script Canvas Tutorial: Creating a Controllable Entity: Step 2: Create an Entity and Add Components to Create a Controllable Entity

<a id="source-step-2-create-an-entity-and-add-components-to-create-a-controllable-entity"></a>

Building a keyboard-driven sphere means creating an entity and equipping it with the **[Mesh](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-static-mesh.md)**, **[Rigid Body]** component, **[Mesh Collider]**, and **[Input](../../../input/input.md)** components. You also set up an input mapping that turns WASD keystrokes into motion along the x and y directions.

**To create a controllable entity**

1. In Lumberyard Editor, right-click the **Perspective** viewport and choose **Create entity**.

1. Over in the **Entity Inspector**, do the following:

1. Set **Name** to **Player**.

1. Click **Add Component**, then pick the **Mesh** component.

1. On the **Mesh** component, beside **Mesh asset**, click the browse (**...**) button, choose the `\SamplesProject\Objects\default\primitive_sphere.cgf` file, and click **OK**.

1. In the viewport, grab the z-axis with the [**Move** tool](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-toolbars.md#lumberyard-editor-toolbars-editmode) and lift the entity off the ground.

1. Back in the **Entity Inspector**, click **Add Component** and add each of these:
   + **Rigid Body Physics**
   + **Mesh Collider**.
   + **Input**

1. On the **Input** component, click the **Input Bindings Editor** icon. The **Asset Editor** opens.

1. In the **Asset Editor**, choose **File**, **New**, **Input Bindings**; for **File name**, type **player**, then click **Save**.

1. Inside the **Edit Asset** window, do the following:

1. Beside **Input Event Groups**, click **+** to create a new input event group.

1. Open the input event group and set **Event Name** to **move_x**.

1. Beside **Event Generators**, click **+** to add an event generator.

1. In the **Class to create** dialog box, click **OK** to add an input class.

1.  Open **move_x**, **Event Generators**, **gamepad_button_a**. For **Input Device Type**, pick **keyboard**.

1. For **Input Name**, pick **keyboard_key_alphanumeric_A**.

1. For **Event value multiplier**, type **-1**.

1. Run through steps C – E again. For **Input Name**, pick **keyboard_key_alphanumeric_D**, and for **Event value multiplier**, leave the default of `1`.

1. Expand the **keyboard_key_alphanumeric_A** event generator and confirm your settings match what's shown below.

1. Inside the **Edit Asset** window, do the following:

1. Beside **Input Event Groups**, click **+** to create a new input event group.

1. Open the input event group and set **Event Name** to **move_y**.

1. Beside **Event Generators**, click **+** to add an event generator.

1. In the **Class to create** dialog box, click **OK** to add an input class.

1. Open **move_y**, **Event Generators**, **gamepad_button_a**. For **Input Device Type**, pick **keyboard**.

1. For **Input Name**, pick **keyboard_key_alphanumeric_W**, and for **Event value multiplier**, leave the default of `1`.

1. Run through steps C – E again. For **Input Name**, pick **keyboard_key_alphanumeric_S**, and for **Event value multiplier**, type **-1**.

1. Expand **keyboard_key_alphanumeric_W** and confirm your settings match what's shown below.

1. Choose **File**, **Save**.

1. On the **Input** component, click the browse (**…**) button, choose the `player.inputbindings` file, and click **OK**.


Prerequisites: [owning section or bus context](prerequisites.md).
