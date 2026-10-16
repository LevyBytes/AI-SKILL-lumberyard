# Creating Weight\-Based Random Selection

<a id="source-creating-weight-based-random-selection-adding-trees-and-bushes-reference-space-model-modifying-the-transform-"></a> <a id="source-overview"></a> <a id="source-creating-weight-based-random-selection"></a> <a id="source-creating-weight-based-random-selection-1"></a> <a id="source-preparing-the-vegetation-entity"></a> <a id="source-creating-a-gradient-entity"></a>

With distribution driven by random selection, the vegetation asset picked for a given grid point shifts from point to point. Each asset's chance of being chosen comes from the weight it's assigned. In this procedure you set those weights and tie into the gradient through the **Vegetation Asset Weight Selector** component.

### Preparing the Vegetation Entity

The vegetation entity—the one carrying the **Vegetation Layer Spawner** component—has to hold a component that supplies selection values for the listed assets, a role filled here by the **Vegetation Asset Weight Selector** component. Adding several assets helps too, though it isn't required; with just one asset listed, that single asset plus bare ground is all you'll end up with after the gradient gets wired in over at [Creating a Gradient Entity](preparing-the-vegetation-entity.md).

**To prepare the vegetation entity**

1. Make sure your entity with the **Vegetation Layer Spawner** carries three or more vegetation assets.

To add more vegetation assets, do the following:

1. Within the **Vegetation Asset List** component's properties, click **+** next to **Embedded Assets**.
**Note**
For your first asset there's no need to click +, since an empty asset shows by default. Just specify the mesh.
Illustration: In the Vegetation Asset List component's properties, next to Embedded Assets, click the plus sign. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-random-distribution-selection.md)).

1. Under the blank asset, shown as **&lt;asset name&gt;**, click **Browse (…)** next to **Mesh Asset**.
Illustration: Under the blank asset, next to Mesh Asset, click Browse (…). ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-random-distribution-selection.md)).

1. In the search bar, type a term such as **flower** and choose a vegetation asset.
Illustration: In the search bar, enter a search term, such as flower, and select a vegetation asset. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-random-distribution-selection.md)).

Run through this step with different assets until you've listed three or more.

Even with several assets specified, only the first one you added shows in the Viewport. The procedures that follow walk you through distributing the vegetation so they all appear.

1. Click **Add Component**, **Vegetation Asset Weight Selector**.

In the next step, [Creating a Gradient Entity](preparing-the-vegetation-entity.md), you wire this component to the gradient, which hands back values from 0.0 to 1.0 at any given spot. Assets then map according to those values together with each asset's weight and order.

### Creating a Gradient Entity

The gradient entity is what feeds the noise signal that the vegetation entity references.

**To create a gradient entity**

1. [Create a child entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md) beneath your vegetation area entity and select it.

1. Give your new entity a descriptive name like **Gradient**.
Illustration: Rename your new entity to a descriptive name, such as Gradient. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-random-distribution-selection.md)).

1. [Add](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-working-adding.md) the component **Perlin Noise Gradient**.

This component produces Perlin noise, a kind of noise that echoes the randomness you see in nature.
**Note**
If the **Gradient** category is missing from your component list, you'll need to enable the **Gradient** gem.

1. Add the required **Gradient Transform Modifier** component.

This component governs how the procedural noise gets generated within world space.

1. Click **Add Required Component** and choose **Vegetation Reference Shape**.

1. Within the **Vegetation Reference Shape** component's properties, click the target button next to **Shape Entity Id**.
Illustration: In the Vegetation Reference Shape component's properties, next to Shape Entity Id, click the target button. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-random-distribution-selection.md)).

1. From the **Entity Outliner**, choose the **TestBox** entity (or whichever entity carries your shape if you named it differently).

The **Shape Entity Id** field fills in with the name of the entity you picked and uses that entity's shape as its reference shape.
Illustration: In the Entity Outliner, select the TestBox entity. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-random-distribution-selection.md)).
