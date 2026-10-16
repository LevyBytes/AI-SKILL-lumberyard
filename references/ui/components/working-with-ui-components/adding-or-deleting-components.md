# Working with UI Components

<a id="source-working-with-ui-components-working-with-ui-slices-creating-a-cascaded-ui-slice-creating-a-ui-slice-"></a> <a id="source-overview"></a> <a id="source-working-with-ui-components"></a> <a id="source-working-with-ui-components-1"></a> <a id="source-adding-or-deleting-components"></a> <a id="source-referencing-ui-elements"></a>

The **UI Editor** lets you add and remove components, point component properties at UI elements, and otherwise manage components.

**Topics**
+ [Adding or Deleting Components](adding-or-deleting-components.md)
+ [Referencing UI Elements](adding-or-deleting-components.md)
+ [Managing UI Components](managing-ui-components.md)

### Adding or Deleting Components

Adding and removing components happens in the [UI Editor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md).

**To add a component to an element**

1. Within the **UI Editor**, pick an element in the **Hierarchy** pane or the Viewport.

To target several elements together, hold **Ctrl** while selecting.

1. Pick any one of these:
   + At the top of the **Properties** panel, click **Add Component**.
   + Right-click within the **Properties** panel and choose **Add Component**.

1. Pick the component to attach: image, text, button, check box, slider, text input, scroll box, fader, mask, layout column, layout row, or layout grid.

1. Refer to the instructions for whichever component you're adding.

**To delete a component from an element**

1. Within the **UI Editor**, pick an element in the **Hierarchy** pane.

1. Within the **Properties** panel, right-click the component and click **Remove**.

### Referencing UI Elements

For some component properties you can name a UI element. As an example, you can name UI elements for **Lua Script** properties.

A UI element becomes a property either by dragging it into the property field or via the pick object button.

**To drag a UI element into a property**
+ Within the **UI Editor**'s **Hierarchy** panel, pick an element and drag it onto the component property over in the **Properties** panel.

**To use the pick object button to reference a UI element**

1. Within the **Properties** panel, beside the property you're assigning an element to, click the pick object button.

1. Pick the element you want, from either the viewport or the **Hierarchy** panel.

The property then fills in with the UI element name.

**To clear the element name from the property**
+ Within the **Properties** panel, beside the property name, click **x**.

After a UI element is named as a property, you can jump to that element from the **Properties** panel.

**To select a UI element from the **Properties** panel**
+ Within the **Properties** panel, double-click the element name.
