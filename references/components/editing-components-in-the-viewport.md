# Editing Components in the Viewport

<a id="source-editing-components-in-the-viewport"></a> <a id="source-editing-components-in-the-viewport-1"></a> <a id="source-editing-a-single-component-in-the-viewport"></a> <a id="source-editing-multiple-components-in-the-viewport"></a>

****

| --- |
| This feature is in [preview] release and is subject to change.  |

As you work with components, you can lock one component for editing, which leaves the entity's other attached components off-limits. The benefit is that you won't accidentally edit any of the entity's other attached components. Picture an entity carrying both **Spline** and **Mesh** components: lock the **Spline** component, adjust the spline as needed, then stop editing.

These components support the feature:
+ **[Box Shape](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-shapes.md)**
+ **[OccluderArea](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-occluder-area.md)**
+ **[Portal](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-portal.md)**
+ **[Polygon Prism Shape](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-polygon-prism.md)**
+ **[Spline](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)**
+ **[Tube Shape](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-tube-shape.md)**
+ **[VisArea](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-vis-area.md)**

**Topics**
+ [Editing a Single Component in the Viewport](editing-components-in-the-viewport.md)
+ [Editing Multiple Components in the Viewport](editing-components-in-the-viewport.md)

Extending this feature to other components means changing the Lumberyard Editor code. For more information, see the [Programmer's Guide to Component Mode](../editor/component-mode/programmer-s-guide-to-component-mode.md).

### Editing a Single Component in the Viewport

On components that support the feature, the component gets locked once you edit its properties in the viewport.

**To edit a single component in Component Mode**

1. In Lumberyard Editor, create an entity. See [Creating an Entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md).

1. In the **Entity Inspector**, choose **Add Component** and select the **Spline** component.
**Example**

An entity with the **Spline** component appears in the viewport.

1. Either double-click the spline in the viewport or, in the **Entity Inspector**, click **Edit**.
**Example**

The manipulator shows up in the viewport and the vertices turn red. Selecting a vertex brings up the manipulator.

Every other component on the entity is dimmed within the **Entity Inspector** and can't be edited.

1. Select a vertex and make changes such as adding, moving, or deleting vertices.

1. When you're finished, either press **Esc** or, on the component in the **Entity Inspector**, click **Done**.

The vertices return to yellow.

### Editing Multiple Components in the Viewport

There are times when Component Mode lets you edit several components at once, which helps when you want to lock one component type for editing. Component Mode allows this in these situations:
+ An entity has dependent components, such as the **Tube Shape** and **Spline** components
+ You select multiple entities that all have the same component that supports Component Mode (such as a **Box Shape**)

**To edit multiple components in Component Mode**

1. In Lumberyard Editor, create an entity. See [Creating an Entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md).

1. In the **Entity Inspector**, choose **Add Component** and then select components that have this feature. See [supported components](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/edit-mode-for-components.md#supported-components-viewport-interaction-model).

1. In the **Entity Inspector**, choose **Edit**. The **Transform** component stays off-limits, but the **Spline** and **Tube Shape** components are active.

1. Make your changes to the component.

1. To switch between components, do one of the following:
   + Select the entity and press **Tab**. The **Entity Inspector** highlights the selected component.
   + In the Lumberyard Editor toolbar menu, choose **Edit** and choose **Edit Next** or **Edit Previous**.
**Example**

The **Transform** component is dimmed, while the **Spline** and **Tube Shape** components remain editable.

The next example shows a radius selected on the **Tube Shape**.

**Note**
The Lumberyard Editor **Edit** menu lists the actions available for whichever component is selected. You're free to reassign shortcuts for everything except the **Save**, **Undo**, and **Redo** actions.

**Example**
For instance, selecting a vertex point on a **Tube Shape** component makes the **Edit** menu display the shortcuts that apply.
