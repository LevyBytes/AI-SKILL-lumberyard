# Script Canvas Tutorial

<a id="source-script-canvas-tutorial-opening-and-closing-a-door-with-trigger-areas-and-variables"></a> <a id="source-script-canvas-tutorial-opening-and-closing-a-door-with-trigger-areas-and-variables-1"></a> <a id="source-prerequisites-2"></a> <a id="source-step-1-create-a-door-and-trigger-area"></a>

In this tutorial you build a door that swings open and shut as your controllable sphere moves into and out of a trigger area.

**Example**

A few separate tasks are involved:
+ Create a trigger area
+ Add event nodes
+ Add variables

### Prerequisites
+ Finish the [Script Canvas Tutorial: Creating a Controllable Entity](../script-canvas-tutorial-creating-a-controllable-entity/prerequisites.md).

**Topics**
+ [Prerequisites](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-tutorial-trigger-areas.md#script-canvas-tutorial-trigger-area-prerequisites)
+ [Step 1: Create a Door and Trigger Area](prerequisites.md)
+ [Step 2: Create a Script to Open and Close the Door](create-a-script-to-open-and-close-the-door.md)

### Step 1: Create a Door and Trigger Area

Build a door and trigger area by creating an entity with child entities, then attaching components to those children.

**To create a door and trigger area**

1. In Lumberyard Editor, right-click the **Perspective** viewport near your controllable sphere and choose **Create entity**.

1. In the **Entity Inspector**, set **Name** to **Door Group**.

1. Create a door as follows:

1. In the **Entity Outliner**, right-click **Door Group** and choose **Create child entity**; the door will live on this child.

1. In the **Entity Inspector**, set **Name** to **Door Mesh**.

1. On the **Door Mesh** entity, click **Add Component** and pick the **[Mesh](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-static-mesh.md)** component.

1. On the **Mesh** component, beside **Mesh asset**, click the browse (…) icon and choose the `SamplesProject\Objects\Primitives\box_1x1.cgf` file.

1. Click **Add Component** and pick the **[Static Physics]** component.

1. Click **Add Component** and pick the **[Mesh Collider]** component. It sets the collision shape for the **Door Mesh** entity.

1. On the **[Transform](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-transform.md)** component, under **Scale**, put **X** at **2.5**, **Y** at **0.5**, and **Z** at **4.0**.

1. Confirm your **Door Mesh** entity matches what's shown below.
**Example**

1. Create a trigger area as follows:

1. Once more, in the **Entity Outliner**, right-click **Door Group** and choose **Create child entity**; the trigger area will live on this child.

1. In the **Entity Inspector**, set **Name** to **Door Trigger**.

1. Click **Add Component** and pick the **[Trigger Area](../../../components/trigger-area/component-properties.md)** component.

1. Using the [**Move** tool](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-toolbars.md#lumberyard-editor-toolbars-editmode), nudge the **Door Trigger** entity so its Z position lines up with the **Door Mesh** entity.

1. On the **Trigger Area** component, click **Add Required Component** and choose **Box Shape**.

1. On the **Box Shape** component, under **Dimensions**, put **X** at **3.0**, **Y** at **9.0**, and **Z** at **6.0**.

1. Click **Add Component** and pick the **[Script Canvas](../script-canvas.md)** component.

1. In Lumberyard Editor, choose **Tools**, **Script Canvas**.

1. From the **Script Canvas** editor, choose **File**, **New Script**.

1. Once the new canvas has loaded, choose **File**, **Save As**.

1. For **File name**, type **door**, then click **Save**.

1. On the **Script Canvas** component, click the browse (**...**) icon, choose the `door.scriptcanvas` file, and click **OK**.

1. Confirm your **Door Trigger** entity matches what's shown below.
**Example**
