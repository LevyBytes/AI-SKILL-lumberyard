# Dynamic Components: Dynamic Components, DynamicLayout, DynamicScrollBox, EBus Interface, UiDynamicScrollBoxDataBus:GetNumElements

<a id="source-dynamic-components"></a> <a id="source-dynamic-components-1"></a> <a id="source-dynamiclayout"></a> <a id="source-dynamicscrollbox"></a> <a id="source-ebus-interface"></a> <a id="source-uidynamicscrollboxdatabusgetnumelements"></a>

Working alongside the [ Layout](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-layout.md) components and the [Scroll Box](../scroll-box.md) component, dynamic components present dynamic content in the user interface.

For in-game examples of finished canvases with dynamic components, open the level **UiFeatures** in the **SamplesProject** project. Hit **Ctrl+G** to enter play, then go to **Components**, **Dynamic Components**. There you can look at various kinds of dynamic layouts and scroll boxes. Hit **Esc** to leave the game.

### DynamicLayout

The **DynamicLayout** component goes on an element that already carries a [**LayoutColumn**](../layout-column.md), [**LayoutRow**](../layout-row.md), or [**LayoutGrid**](../layout-grid.md) component. It lets you vary how many children the layout element has at run time.

The layout element (1) resizes itself dynamically to hold its children. Its first child (2) acts as the prototype. To hit the child count you asked for, the UI system copies that prototype repeatedly while the game runs.

![Image not found]

How the layout element auto-resizes depends on which layout type it is.

For [**LayoutColumn**](../layout-column.md) and [**LayoutRow**](../layout-row.md) elements, the layout element resizes so every child stays the same size as the prototype.

For a [**LayoutGrid**](../layout-grid.md) element, the **LayoutGrid** component's cell size dictates child size. The grid's initial size sets how many children fit in each row or column, depending on the fill direction or **Order** settings. Set the **Starting with** fill direction to **horizontal** and the UI system uses the grid's initial width to count how many children land in each row. Pick **vertical** and it instead uses the initial height to count how many land in each column.

![Image not found]

**To use a dynamic layout component**

1. Within the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), add a **LayoutRow**, **LayoutColumn**, or **LayoutGrid** prefab by choosing **New**, **Element from Prefab** and then picking one of the layout elements.

This becomes the frame that holds your dynamic content.

1. Attach a **DynamicLayout** component to your layout component: in the **Properties** pane, choose **Add Component**, **DynamicLayout**.

Set **Num Cloned Elements** to the number of children you want created at the start.

1. Make a child entity carrying an **Image** component by right-clicking your layout component in the **Hierarchy** pane and choosing **New**, **Element from Prefab**, **Image**.

This image becomes the prototype that gets cloned and filled with dynamic content.

### DynamicScrollBox

The **DynamicScrollBox** component goes on an element that already carries a **ScrollBox** component. It lets you vary how many children the scroll box's element has at run time.

The content element resizes itself dynamically to hold its children. Its first child stands in as the prototype. To reach the child count you specified, the UI system clones that prototype over and over as the game runs.

With the **DynamicScrollBox** component, only the smallest number of child elements needed for display actually get created. That sets it apart from the **DynamicLayout** component, which builds every child at run time and can eat a lot of resources. A **DynamicScrollBox**'s elements are recycled as the user scrolls, so the scroll box can mimic a huge number of children while staying performant.

The **DynamicScrollBox** component positions its children automatically and resizes the content element to match their bounding box. Each child matches the prototype element's size. Children default to a left-to-right row; turn vertical scrolling on and they instead stack top-down in a column.

**To use a dynamic scroll box component**

1. Within the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), add a **Scrollbox** prefab by clicking **New**, **Element from Prefab**, **ScrollBox**.

This becomes the frame that holds your dynamic content.

1. Attach a **DynamicScrollbox** component to your scroll box component: in the **Properties** pane, choose **Add Component**, **DynamicScrollbox**.

Set **Default Num Elements** to the number of children you want created at the start. This mostly serves previewing a canvas in **Preview** mode, since the real child count comes from a custom component implementing the `UiDynamicScrollBoxDataBus`.

1. Make a child entity carrying an **Image** component by right-clicking your scroll box component in the **Hierarchy** pane and choosing **New**, **Element from Prefab**, **Image**.

This image becomes the prototype that gets cloned and filled with dynamic content.

The **DynamicScrollBox** component asks a bus named `UiDynamicScrollBoxDataBus` how many children the content element ought to have. It also uses a bus named `Ui DynamicScrollBoxElementNotificationBus` to flag when a child is about to appear, which is where you populate that child with dynamic content. To make this work, you build a custom component implementing both buses and add it to the scroll box element.

### EBus Interface

The notification functions below let you talk to other components of your game through the EBus interface.

For more on using the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

### UiDynamicScrollBoxDataBus:GetNumElements

Implement this bus to tell a dynamic scroll box how many children to clone.

Returns the number of children that the dynamic scroll box should clone.

**Parameters**
None

**Return**
Number of children to clone.
