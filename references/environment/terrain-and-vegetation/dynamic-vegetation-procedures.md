# Dynamic Vegetation Procedures: Dynamic Vegetation Procedures

<a id="source-dynamic-vegetation-procedures"></a> <a id="source-dynamic-vegetation-procedures-1"></a>

Crafting convincing dynamic vegetation in Lumberyard begins with a handful of basic procedures, which you can then extend with limitless customization.

You can run through these procedures in the order shown, which lays out a basic workflow, or simply cherry-pick the ones you need. The examples throughout these procedures draw on assets from the Starter Game project.

The table below sums up each documented procedure, what it's for, and which components it uses.

****

| Procedure | Purpose | Components Used |
| --- | --- | --- |
| [Creating a Vegetation Layer](creating-a-vegetation-layer.md) | The first basic step in creating dynamic vegetation. Establishes the size and shape of your vegetation area and adds vegetation assets. | Vegetation Layer Spawner, a Shape component, and Vegetation Asset List |
| [Using Gradients to Create Random Distribution](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/dynamic-vegetation-procedures-gradient-random-selection.md) | Gradients can create a random, natural look in the selection and placement of your vegetation. You add a Gradient component to a separate entity and reference it from the Vegetation Layer Spawner entity. | On the **Gradient** entity: **Perlin Noise Gradient** and **Gradient Transform Modifier** On the **Vegetation Layer Spawner** entity: **Vegetation Asset Weight Selector** and **Vegetation Distribution Filter** |
| [Adding Scale, Rotation, and Position Modifiers](adding-scale-rotation-and-position-modifiers/adding-a-scale-modifier.md) | Changes the look of your vegetation even more by adding scale, rotational, and positional variances. Uses the gradient that you created in the previous procedure. | Vegetation Rotation Modifier, Vegetation Scale Modifier, and Vegetation Position Modifier |
| [Saving the Vegetation Area as a Slice](saving-the-vegetation-area-as-a-slice.md) | Save your vegetation as a slice so that you can place instances of it in multiple areas of your level. |  |
| [Expanding Vegetation Coverage](expanding-vegetation-coverage.md) | Expand your vegetation coverage to use in another area or to cover your entire level. | **Vegetation Reference Shape** or **Shape** component |
| [Blocking Vegetation in Select Areas](blocking-vegetation-in-select-areas.md) | Create a vegetation blocker to prevent vegetation from appearing in a specific area of your level. | **Vegetation Layer Blocker** and a **Shape** component |
