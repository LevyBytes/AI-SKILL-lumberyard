# Adding Scale, Rotation, and Position Modifiers: Adding a Position Modifier

<a id="source-adding-a-position-modifier"></a>

A position modifier displaces each vegetation instance by an amount the gradient dictates, which breaks up the grid-like look of the vegetation.

**To add a position modifier**

1. Select the **BasicCoverage** entity.

1. In the **Entity Inspector**, add the **Vegetation Position Modifier** component.

On its own this component does nothing yet, since nothing has told it how the values should be spread.

1. In the **Vegetation Position Modifier** component's properties, under **Position X**, **Gradient**, next to **Gradient Entity Id**, click the target.

1. In the **Entity Outliner**, select **Gradient**.

The **Gradient Entity Id** field populates with the entity name.

What you get is a small amount of x-axis variation across the specified ranges (the default runs from -0.3 to 0.3). To increase the spread, change the **Range Min** and **Range Max** values.

1. In the **Vegetation Position Modifier** component's properties, under **Position Y**, **Gradient**, next to **Gradient Entity Id**, click the target.

1. In the **Entity Outliner**, select **Gradient**.

The **Gradient Entity Id** field populates with the entity name.

Here you feed the very same gradient signal into both the x and y modifiers, so each receives an identical offset. The effect is that all the vegetation slides together along one diagonal rather than x varying independently from y.

You can change this behavior by supplying extra values in the **Position Y** properties.
**Note**
Another way around the issue is to apply a gradient modifier to the gradient you already have, or to build a separate gradient and link it instead.

1. Under **Position Y**, expand the **Advanced** header and check **Enable Transform**.

1. For a swizzling result along the y-axis, plug in the values below or something close to them.

   | Transform | X | Y | Z |
   | --- | --- | --- | --- |
   | **Translate** | 0.5 | 0.5 | 0.0 |
   | **Scale** | -1.0 | -1.0 | 1.0 |
   | **Rotate** | 0.0 | 0.0 | 45.0 |


Prerequisites: [owning section or bus context](adding-a-scale-modifier.md).
