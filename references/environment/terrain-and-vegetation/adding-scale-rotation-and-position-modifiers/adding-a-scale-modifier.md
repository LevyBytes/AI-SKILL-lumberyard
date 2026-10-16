# Adding Scale, Rotation, and Position Modifiers

<a id="source-adding-scale-rotation-and-position-modifiers-expanding-vegetation-coverage-creating-a-vegetation-layer-saving-the-vegetation-area-as-a-slice-"></a> <a id="source-overview"></a> <a id="source-adding-scale-rotation-and-position-modifiers"></a> <a id="source-adding-scale-rotation-and-position-modifiers-1"></a> <a id="source-adding-a-scale-modifier"></a> <a id="source-adding-a-rotation-modifier"></a>

You'll need a [vegetation layer](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/dynamic-vegetation-procedures-create-vegetation-layer.md) in place before this procedure will work.

Once you've [added a gradient for random selection](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/dynamic-vegetation-procedures-gradient-random-selection.md), the choice of vegetable looks varied, yet a grid-like layout persists. That happens because every plant of a given type shares one size, points the same way, and sits exactly on a grid point.

To fix that, apply these modifiers:
+ **Add a scale modifier** – Changes how large the vegetation is. By defining a scale range, you grow or shrink plants while their original proportions stay intact.
+ **Add a rotation modifier** – Alters which way the vegetation points. Here you'll adjust only rotation about the z-axis.
+ **Add a position modifier** – Adjusts where plants land relative to the grid points. You can nudge them by different amounts along the x-, y-, and z-axes. Shifting x and y slides the plants across the ground plane, while shifting z raises or lowers where a plant emerges (this procedure leaves the z-axis alone).

Layering these modifiers onto your vegetation produces a natural, lifelike result.

### Adding a Scale Modifier

A scale modifier introduces variation in vegetation size.

**To add a scale modifier**

1. Select the **BasicCoverage** entity.

1. In the **Entity Inspector**, add the **Vegetation Scale Modifier** component.

On its own this component does nothing yet, since nothing has told it how the values should be spread.

1. In the **Vegetation Scale Modifier** component's properties, under **Gradient**, next to **Gradient Entity Id**, click the target.

1. In the **Entity Outliner**, select **Gradient**.

The **Gradient Entity Id** field populates with the entity name.

Both **Range Min** and **Range Max** start at 1.0 by default on this component, which is why you don't see any change yet.

1. Adjust the **Range Min** value to `0.4` and the **Range Max** value to `1.25`.

**Range Min** ties the scale to the lowest values of the gradient signal, and **Range Max** ties it to the highest. Since the gradient signal ranges from black through white, each vegetation instance receives a scale somewhere between that minimum and maximum.

### Adding a Rotation Modifier

A rotation modifier introduces variation in how the vegetation is rotated.

**To add a rotation modifier**

1. Select the **BasicCoverage** entity.

1. In the **Entity Inspector**, add the **Vegetation Rotation Modifier** component.

On its own this component does nothing yet, since nothing has told it how the values should be spread.

1. In the **Vegetation Rotation Modifier** component's properties, under **Rotation Z**, **Gradient**, next to **Gradient Entity Id**, click the target.

1. In the **Entity Outliner**, select **Gradient**.

The **Gradient Entity Id** field populates with the entity name.
