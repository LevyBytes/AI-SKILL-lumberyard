# Creating a UI Slice: Creating a UI Slice

<a id="source-creating-a-ui-slice"></a> <a id="source-creating-a-ui-slice-1"></a>

A slice may hold any number of UI elements. Every UI element in a slice, however, has to live within a single parent element.

You needn't select every element bound for the new slice. Selecting just one element pulls all of its children into the slice as well.

**To create a UI slice**

1. Within the **UI Editor**, in the **Hierarchy** pane or the viewport, pick the top-level parent entity to include in the slice.

1. Right-click that parent entity and pick **Make New Slice from Selection**.

1. Save the slice under a descriptive name.
**Tip**
Since you may end up with many slices for different purposes, we suggest naming them meaningfully and arranging them deliberately across directories and subdirectories.

For a slice to appear in the slice library **New**, **Element** menu, save it within the `UI/Slices/Library` directory. That directory sits either in the project root or inside any enabled gem's asset root. Putting a slice in the library menu makes it a handy, reusable building block for your canvases.

Slices made in the **UI Editor** carry the same `.slice` extension as those made in the main Lumberyard Editor. Even so, you can't instantiate inside the **UI Editor** a slice you created in the main Lumberyard Editor; attempting it makes Lumberyard show a warning. For smoother workflow, keep your UI slices in a different directory from your main Lumberyard Editor slices.
