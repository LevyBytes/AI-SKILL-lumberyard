# Creating a Detached UI Slice: Creating a Detached UI Slice

<a id="source-creating-a-detached-ui-slice"></a> <a id="source-creating-a-detached-ui-slice-1"></a>

A detached UI slice can be made from an existing UI slice instance. Creating one has the UI system strip away—flatten—every reference to child slices. Carrying the button example forward from the previous section, suppose you saved the image slice instance together with its child text slice instance as a detached slice called `Button2`. That detached `Button2` references no other slices; it's simply a slice holding two entities. A change pushed to the text slice afterward wouldn't touch the text inside any `Button2` instance.

**To create a detached UI slice**

1. Pick the root of a set of elements, or a root plus one or more child entities. The child entities under that root may be individual elements, slices, or a blend of both.

1. Right-click the selection and pick **Make Detached Slice from Selected Entities**.
**Note**
When any of your selected elements are slice instances, two options surface: **Make Detached Slice from Selected Entities** and **Make Cascaded Slice from Selected Slices & Entities**.

1. Save the slice under a descriptive name.
