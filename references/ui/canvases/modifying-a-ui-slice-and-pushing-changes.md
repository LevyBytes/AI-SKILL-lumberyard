# Modifying a UI Slice and Pushing Changes: Modifying a UI Slice and Pushing Changes

<a id="source-modifying-a-ui-slice-and-pushing-changes"></a> <a id="source-modifying-a-ui-slice-and-pushing-changes-1"></a>

Within the **UI Editor**, editing UI slices and pushing changes works much as it does in the main Lumberyard Editor. For more on pushing changes through Lumberyard's component entity system, see [Working with Slices](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slices.md).

These conventions hold when working with slices in the **UI Editor**:
+ Select an entity belonging to a slice instance and the **Properties** pane highlights in orange whichever properties differ between that entity and the slice it came from.
+ A UI slice may reference only entities inside itself—never any entity outside the slice.

Within the **Hierarchy** pane, elements that belong to a slice show up blue. Bold blue marks an element as the slice's root. Inside that root, an italic element marks a child slice.

**Example**
+ The element **Background** sits outside any slice.
+ **FontRenderingButton** is a root element whose child element **Text** lives within `submenubutton.slice`.

You can rename an instantiated slice locally, which masks the name of the slice it came from.

**To determine the slice that the element instantiated from**
+ Hover over the element. A tooltip surfaces the slice name and its path.

**To push local changes to the slice**

1. Right-click within the **Properties** pane, or on selected UI elements in the **Hierarchy** pane.

1. From the context menu, pick **Push to Slice**.
