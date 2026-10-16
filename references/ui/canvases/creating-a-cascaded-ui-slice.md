# Creating a Cascaded UI Slice: Creating a Cascaded UI Slice

<a id="source-creating-a-cascaded-ui-slice"></a> <a id="source-creating-a-cascaded-ui-slice-1"></a>

A cascaded slice is one that holds instances of other slices. Beyond holding entities of their own, cascaded slices can store overrides for both component and entity properties.

When you build a cascaded slice, the UI system keeps references to the slices that act as its child entities. So, for example, an image slice might serve as parent while a text slice serves as child; select both and form a cascaded slice named `Button`. Every instance of `Button` you spin up then references both the image slice and the text slice. Push a font change to the text slice afterward and it ripples through every `Button` instance plus any other instances of that text slice.

**To create a cascaded slice**

1. Pick the root of a set of elements. The child entities beneath that root can be individual elements, slices, or some mix.
**Note**
When your root isn't already in a slice and you want to preserve child slice references, you have to select the child slices in this step too. Selecting only the root leaves just one option: **Make New Slice from Selection**, which produces a detached UI slice (flattening child references).

1. Right-click the selection and pick **Make Cascaded Slice from Selected Slices & Entities**.

1. Save the cascaded slice under a descriptive name.
