# Blocking Vegetation in Select Areas: Blocking Vegetation in Select Areas

<a id="source-blocking-vegetation-in-select-areas"></a> <a id="source-blocking-vegetation-in-select-areas-1"></a>

Within your level you can carve out zones that keep vegetation from showing up. This is handy, for instance, for clearing the ground around buildings or homes where plants don't belong.

**To block vegetation in select areas**

1. Create an entity and name it *Blocker*.

1. Click **Add Component** and select the **Vegetation Layer Blocker** component.

1. Click **Add Required Component** and select a shape, such as the **Box Shape** component.

1. In the **Box Shape** component properties, for **Dimensions**, supply x-, y-, and z-axis figures such as `6.0`, `6.0`, and `4.0`.

1. Move the **Blocker** entity to the vegetation area. Wherever its shape sits, vegetation is held back.
**Example**

Dropping a box-shaped vegetation blocker into the same spot as a **Mesh** component clears vegetation both inside and around the tower mesh.
