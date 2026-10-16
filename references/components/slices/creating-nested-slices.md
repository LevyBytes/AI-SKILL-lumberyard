# Creating Nested Slices: Creating Nested Slices

<a id="source-creating-nested-slices"></a> <a id="source-creating-nested-slices-1"></a>

When a slice holds instances of other slices, it is a nested slice. A nested slice can keep its own overrides for component and entity properties. It is also free to hold entities of its own.

To picture this, imagine you have a slice named `wheel.slice` made up of a single wheel. You have a second slice named `motorcyle_body.slice` made up of an engine, a seat, and a frame. You then create a fresh slice named `motorcycle.slice`, add two wheel slice instances along with one motorcycle body slice instance, and save what you changed. At that point the body and wheel slices sit nested within the motorcycle slice.

**To create a nested slice**

1. Within the **Entity Outliner**, drag one or more slices onto a different slice. The dragged slices turn into child entities of the slice you dropped them onto.

1. Right-click the parent entity and pick **Create slice**.

1. The **Create Slice** dialog box opens, letting you choose between making a fresh slice or a nested slice. Pick **Nested Slice**.
![Choose Nested Slice in the Create Slice dialog box.]

1. Type a file name for the slice, then save.

After you build a slice hierarchy, you get to select the root slice for it. That comes in handy with a large slice hierarchy when you want to jump quickly among the slice instances.

**To move up or down the slice hierarchy**

1. Inside the **Entity Outliner**, find a child entity within the slice hierarchy, right-click it, and pick **Select slice root**.

1. From the dialog menu, look over the slice hierarchy for the chosen slice.
![Select the slice root in the Entity Outliner.]

1. Pick a slice to select it within the **Entity Outliner**.

**Note**
To grab the topmost slice in the hierarchy, select a slice and press **Shift+R**.
To grab the next parent slice upward, press **R**.
