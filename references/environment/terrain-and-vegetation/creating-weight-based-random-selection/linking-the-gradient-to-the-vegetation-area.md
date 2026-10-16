# Creating Weight\-Based Random Selection: Linking the Gradient to the Vegetation Area

<a id="source-linking-the-gradient-to-the-vegetation-area"></a>

The gradient you built can't influence the vegetation until you reference it from inside the vegetation area. In other words, whichever component you reference the gradient from (here, the **Vegetation Asset Weight Selector**) draws on the gradient's data when it selects its values.

You're free to reference the gradient you created from any number of components. In the procedure [Adding Scale, Rotation, and Position Modifiers](../adding-scale-rotation-and-position-modifiers/adding-a-scale-modifier.md), this same gradient feeds the vegetation modifiers.

**To link the gradient entity to the vegetation entity**

1. Pick the entity **BasicCoverage**.

1. On the **Vegetation Asset Weight Selector** component's properties, click the target next to **Gradient Entity Id**.
Illustration: In the Vegetation Asset Weight Selector component's properties, next to Gradient Entity Id, click the target. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-random-distribution-selection.md)).

1. From the **Entity Outliner**, choose the **Gradient** entity.

The **Gradient Entity Id** field fills in with the entity name.

Your vegetation area should now show variation across its vegetation selection.
Illustration: Vegetation area with random selection of listed assets. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-random-distribution-selection.md)).


Prerequisites: [owning section or bus context](preparing-the-vegetation-entity.md).
