# Editing Slices in a New Tab: Editing Slices in a New Tab

<a id="source-editing-slices-in-a-new-tab"></a> <a id="source-editing-slices-in-a-new-tab-1"></a>

While editing a UI slice instance inside a canvas, the context menu's **Push to Slice** sends along whichever local changes you select. For simplicity, though, you might prefer to edit the slice within its own context. One approach: spin up an empty UI canvas, then instantiate the slice into it for editing. The **UI Editor** streamlines this with its **Edit slice in new tab** feature.

**To edit a slice in a new tab**

1. Within the **Hierarchy** pane, right-click a slice element.

1. Pick **Edit slice in new tab** and then pick the slice you'd like to edit. Several choices show up only when the selected element is an instance of a cascaded slice.

The chosen slice opens in a fresh tab labeled **Slice: **slice name****.

1. Edit the slice in that new tab.
**Note**
Any elements you add to the slice have to be children of the slice instance. Elements placed outside the slice instance won't be saved, since this is just a temporary canvas for editing the slice.

1. Once done, pick **File**, **Save Slice** to write your changes back to the slice.
