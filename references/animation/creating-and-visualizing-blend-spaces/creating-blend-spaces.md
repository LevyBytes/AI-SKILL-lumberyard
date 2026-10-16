# Creating and Visualizing Blend Spaces: Creating Blend Spaces

<a id="source-creating-blend-spaces"></a>

Making a blend space means you add a blend tree node plus a blend space node, then fill in values for the blend space node's attributes.

Out of its **Output Pose** port, a blend space node emits a pose. Route that output into the **Input Pose** port of the **Final Output** node, or into the input port of any other node that takes a pose as input.

These are the ports the **Blend Space 1D** node carries:
+ **X** – The value at this input port marks the current position of interest within the 1D blend space.
+ **Output Pose** – The blend space node works out the blended motion matching the current position of interest and sends that motion out this port.

These are the ports the **Blend Space 2D** node carries:
+ **X** – The value at this input port is the x-coordinate of the current position of interest within the 2D blend space.
+ **Y** – The value at this input port is the y-coordinate of the current position of interest within the 2D blend space.
+ **Output Pose** – The blend space node works out the blended motion matching the current position of interest and sends that motion out this port.

**To create a blend space and specify attributes**

1. Within the Animation Editor, on the **Anim Graph** tab in the top middle pane, right-click the grid, then pick **Create Node**, **Sources**, **Blend Tree**.

1. Open the **Blend Tree** node by double-clicking it to reach the blend tree view.

1. Drop a blend space node into the blend tree using one of these approaches:
   + On the **Anim Graph** tab, in the blend tree view, right-click the grid, then pick **Create Node**, **Blending**, **Blend Space 2D** or **Blend Space 1D**.
   + From the **Anim Graph Palette**, on the **Blending** tab, drag the **Blend Space 2D** or **Blend Space 1D** icon into the blend tree view.

1. Double-click the blend space node to move into the blend space view. With the **Blend Space 2D** node, your view ought to resemble the following:

1. Over in the **Attributes** pane, set values for the blend space node's attributes. These values configure your blend space.
**Note**
Undock the **Attributes** pane so you can read the attributes and values without scrolling.
   + To go with provided values for the xy-axes, do this:

1. For **Calculation method (X-Axis)**, choose **Automatically calculate motion coordinates**.

1. For **X-Axis Evaluator**, choose a common motion characteristic.

1. For **Calculation method (Y-Axis)**, choose **Automatically calculate motion coordinates**.

1. For **Y-Axis Evaluator**, choose another common motion characteristic.
   + To supply custom values for the xy-axes, do this:

1. For **Calculation method (X-Axis)**, choose **Manually enter motion coordinates**.

1. For **Calculation method (Y-Axis)**, choose **Manually enter motion coordinates**.

Mixing provided and custom values works too. As an example, you could hand-enter motion coordinates for the x-axis while having the **Travel distance** evaluator calculate them automatically for the y-axis.

1. In the **Attributes** pane, for **Motions**, click the **+** button to bring in the source motion assets for your blend space.

1. Within the **Motion Selection Window**, pick the motions you want added to the blend space, then click **OK**.
   + The coordinate value calculates on its own if you picked **Automatically calculate motion coordinates** for **Calculation method** and chose a motion characteristic for the **Evaluator**.
   + You have to key in coordinate values if you picked **Manually enter motion coordinates** for **Calculation method**.

1. Once your motions sit in the blend space and the coordinate values are worked out, confirm that your blend space view resembles the following:

1. Within the blend space view, do this:

1. Drag inside the blend space to shift the point of interest (shown as a red dot).

1. With the point highlighted, the matching motion is computed automatically by blending the motions held at the three vertices of the triangle. Check the blend weights shown beside each of the motions.

1. Notice how motions nearer the point carry a higher blend weight than motions farther off.

1. Over in the **Attributes** pane, you can do this:
   + View the coordinate values for each motion
   + Change the values to remap the animations and the blend space graph
   + Remove a motion from the blend space


Prerequisites: [owning Creating and Visualizing Blend Spaces context](prerequisites.md).
