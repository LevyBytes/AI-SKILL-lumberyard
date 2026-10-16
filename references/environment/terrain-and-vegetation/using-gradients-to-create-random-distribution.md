# Using Gradients to Create Random Distribution: Using Gradients to Create Random Distribution

<a id="source-using-gradients-to-create-random-distribution"></a> <a id="source-using-gradients-to-create-random-distribution-1"></a>

Gradients show up across many parts of Lumberyard, including audio and AI. In dynamic vegetation especially, they're valuable for giving the spread of plants a believably random appearance.

To make distribution look random, lean on gradients to drive both random selection and random placement.

Before tackling these procedures, you first have to [create a vegetation layer](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/dynamic-vegetation-procedures-create-vegetation-layer.md).

With random selection, the plant chosen for any given grid point can differ. How likely an asset is to be picked comes down to the weight you give it. Weight-based random selection is built with the **Vegetation Asset Weight Selector** component.

With random placement, certain grid points carry vegetation while others stay bare. The **Vegetation Distribution Filter** caps how much vegetation the **Vegetation Layer Spawner** component generates.

**Topics**
+ [Creating Weight-Based Random Selection](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-random-distribution-selection.md)
+ [Random Placement Using the Vegetation Distribution Filter](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-random-distribution-placement.md)
