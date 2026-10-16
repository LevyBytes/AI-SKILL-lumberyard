# Creating a Slice: Creating a Slice

<a id="source-creating-a-slice"></a> <a id="source-creating-a-slice-1"></a>

Any number of entities, each with its own transform hierarchy, may live in a slice — but the slice itself is required to have a single transform root. Because of that, resizing and repositioning child entities leaves the parent entity untouched. Resize or reposition the parent entity, though, and the child entities shift right along with it.

**To create a slice**

1. From the viewport or the **Entity Outliner**, pick one or more entities you want the slice to include.

1. From the viewport or the **Entity Outliner**, choose **Create slice**.

1. Write the slice file to wherever you prefer. Saving slices into your game project folder is the recommendation. Give your slices descriptive names and sort them into directories and subdirectories.

**Note**
Should you want Lumberyard Editor to append a number to your slices automatically (for instance, *NewSlice001*), that option can be turned on in the **General Settings**. See [General Settings](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-customizing.md#lumberyard-editor-customizing-preferences-general) for further detail.
For several entities to be saved into one slice, they need a single transform root. Without one, a **Cannot Create Slice** dialog box pops up and offers to resolve the problem by building a root entity for you. Choose **Yes** to have a root entity created as part of making the slice.

Illustration: Choose Yes in the Cannot Create Slice dialog box to create a root entity while creating the slice. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slices-creating.md)).

A slice can also be created out of another slice. Doing so makes a fresh slice that stops inheriting from the slice it came from.

For example, given a slice instance called `car.slice`, you could use it to build a new, detached slice named `bus.slice`. The result is two independent slices that no longer inherit from one another.

**To create a slice from an existing slice and remove inheritance**

1. Within the **Entity Outliner**, select and right-click whichever slice instance you want.

1. Choose **Create detached slice**.

1. Type a file name for the slice, then save.
