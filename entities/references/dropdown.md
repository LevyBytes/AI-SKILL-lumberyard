# Dropdown, Dropdownoption, Droptarget, Dynamic Components ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Dropdown; DropdownOption; DropTarget; Dynamic Components; First Focus Element; Interactive Components; Properties for Interactive Components; Input Enabled; Multi\-Touch Input Enabled; Navigation; States; Layout Components.

## Dropdown

### Dropdown

Add the **Dropdown** component to an element to give it drop-down menu behavior. Use it with child elements that hold content, since those children supply what the drop-down menu displays.

The **Dropdown** component can be paired with the **DropdownOption** component, which lets you configure options that change the menu's text and icon once one is chosen.

For in-game examples of finished canvases that use the **Dropdown** component, open the level UiFeatures in the SamplesProject project. Hit **Ctrl+G** to enter play, then go to **Components**, **Interactable Components**, **Dropdown**. There you can look at **Simple Dropdowns**, **Nested Dropdowns**, **Multiple Select & Functionality**, and **Using UI Components and Dropdowns**. Hit **Esc** to leave the game.

To open those same canvases in the **UI Editor**, head to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Dropdown` directory. The canvases you can open are:
+ `MultipleFunc.uicanvas` – Multiple selection drop-down menu and functional drop-down menu (perform actions on a ball such as create, destroy, move, and change color)
+ `Nested.uicanvas` – Two levels and multilevel with siblings submenus
+ `Simple.uicanvas` – Simple selection drop-down menu, selection drop-down menu with icons, expand on pause drop-down menu, and expand on pause with icons
+ `UsingUi.uicanvas` – Drop-down menus with a scroll box, image, check box, slider, and radio buttons

A ready-made **Dropdown** element can be pulled from the slice library. Doing so drops a drop-down menu plus three options and their image elements straight into your **Hierarchy** pane.

![Image not found]

**To add a Dropdown element from the slice library**
+ Within the [**UI Editor**](ui-editor-using.md), pick **New**, **Element from Slice Library**, **Dropdown**.

**To edit a Dropdown component**
In the **Properties** pane of the [**UI Editor**](ui-editor-using.md), open **Dropdown** and set the following as needed:
**Interactable**
Refer to [Properties](ui-editor-components-interactive-properties.md) for editing the shared interactive component settings.
**Elements, Content**
Pick an element from the list. This names the entity shown when the drop-down menu expands.
**Elements, Expanded Parent**
Drop an element into the **Expanded Parent** box to name the entity that serves as parent while the menu is expanded — the mechanism behind layering drop-down menus.
**Elements, Text Element**
Pick an element from the list to name the entity that shows the text for whichever option is selected.
**Elements, Icon Element**
Pick an element from the list to name the entity that shows the icon for whichever option is selected.
**Options, Expand on Hover**
Tick to have the menu open on pause and close on exit.
**Options, Wait Time**
Set the seconds of delay before a paused menu expands, or an exited one collapses.
**Options, Collapse on Outside Click**
Tick to have the drop-down menu close when you click outside it.
**Dropdown States, Expanded**
Click plus to add states for the drop-down menu while it's expanded.
**Actions, Expanded**
Type a string; the UI canvas dispatches it as an action the moment the drop-down menu expands.
**Actions, Collapsed**
Type a string; the UI canvas fires it as an action once the drop-down menu collapses.
**Actions, Option Selected**
Type a string that the UI canvas emits as an action whenever a drop-down option gets chosen.

## DropdownOption

### DropdownOption

Add the **DropdownOption** component to an element to turn it into one of the choices in a drop-down menu. A few things to keep in mind when using the **DropdownOption** component:
+ The **DropdownOption** works together with the **Dropdown** component on an element.
+ The **DropdownOption** needs an interactive component, usually a **RadioButton** component, so that only one choice can be active in the drop-down menu at a time.
+ Its child elements usually carry the **Text** component, which shows up once the option is selected.

For an in-game example of a finished canvas using the **DropdownOption** component, open the level UiFeatures in the SamplesProject project. Hit **Ctrl+G** to enter play, then go to **Components**, **Interactable Components**, **Dropdown**, **Using UI Components and Dropdowns**. Hit **Esc** to leave the game.

To open this same canvas in the **UI Editor**, head to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Dropdown` directory and open the `UsingUi.uicanvas` file. That canvas shows a drop-down menu paired with a scroll box, image, check box, slider, and radio buttons.

**To edit a DropdownOption component**
In the **Properties** pane of the [**UI Editor**](ui-editor-using.md), open **DropdownOption** and set the following as needed:
**Interactable**
Refer to [Properties](ui-editor-components-interactive-properties.md) for editing the shared interactive component settings.
**Elements, Owning Dropdown**
Pick an element from the list that holds the **DropdWown** component. This is the element that gets updated when this option is chosen.
**Elements, Text Element**
Pick an element from the list that shows the text for this option. That text appears on the owning drop-down menu once this option is selected (as long as the menu has a **Text Element** set).
**Elements, Icon Element**
Pick an element from the list that shows the icon for this option. That icon appears on the owning drop-down menu once this option is selected (as long as the menu has an **Icon Element** set).

## DropTarget

### DropTarget

Add the **DropTarget** component to build drag-and-drop behavior together with the **Draggable** component.

Since drag-and-drop behavior varies by game, the **Draggable** and **DropTarget** components are built to work alongside scripting or C++ that spells out what the drag and the drop should do.

To attach the **DropTarget** component to a UI element, go through the **Add Component** menu in the **Properties** pane.

The picture below shows a **DropTarget** component example in which color has been wired into the state actions for **Drop States**.

![Image not found]

As with the interactive components, properties like navigation settings and state actions come built into the **DropTarget** component.

**To edit a DropTarget component**
In the **Properties** pane of the [**UI Editor**](ui-editor-using.md), open **DropTarget** and set the following as needed:
**Drop States**
For a valid or invalid drop state, define how this element and its children appear across color, alpha, sprite, or font. A drop target's drop state is normal by default, meaning nothing is visually overridden.
Mid-drop, a drop target component sits in either the **Valid** or **Invalid** state. Since the component has no built-in sense of what makes a drag-and-drop valid, you rely on a script or C++ to switch it among the **Normal**, **Valid**, and **Invalid** states. That's typically done by connecting to the `UiDropTargetNotifications` bus and watching for the `OnDropHoverStart` and `OnDropHoverEnd` notifications.
**Navigation**
During a drag-and-drop, these navigation settings control keyboard and gamepad navigation. On the keyboard, hitting **Enter** while on a draggable element drops you into drag mode; from there the arrow keys carry it from one drop target to the next, following whatever you configure here.
**Actions, On Drop**
Type a string; the UI canvas emits it as an action each time a draggable comes to rest on this drop target. For finer control, we suggest using the `UiDropTargetNotifications` bus instead.
For a simple drop target Lua script example, open `DropTarget.lua` in `Gems\LyShineExamples\Assets\UI\Scripts\LyShineExamples\DragAndDrop`.

## Dynamic Components

### Dynamic Components

Working alongside the [ Layout](ui-editor-components-layout.md) components and the [Scroll Box](ui-editor-components-scrollbox.md) component, dynamic components present dynamic content in the user interface.

For in-game examples of finished canvases with dynamic components, open the level **UiFeatures** in the **SamplesProject** project. Hit **Ctrl+G** to enter play, then go to **Components**, **Dynamic Components**. There you can look at various kinds of dynamic layouts and scroll boxes. Hit **Esc** to leave the game.

### DynamicLayout

The **DynamicLayout** component goes on an element that already carries a [**LayoutColumn**](ui-editor-components-layout-column.md), [**LayoutRow**](ui-editor-components-layout-row.md), or [**LayoutGrid**](ui-editor-components-layout-grid.md) component. It lets you vary how many children the layout element has at run time.

The layout element (1) resizes itself dynamically to hold its children. Its first child (2) acts as the prototype. To hit the child count you asked for, the UI system copies that prototype repeatedly while the game runs.

![Image not found]

How the layout element auto-resizes depends on which layout type it is.

For [**LayoutColumn**](ui-editor-components-layout-column.md) and [**LayoutRow**](ui-editor-components-layout-row.md) elements, the layout element resizes so every child stays the same size as the prototype.

For a [**LayoutGrid**](ui-editor-components-layout-grid.md) element, the **LayoutGrid** component's cell size dictates child size. The grid's initial size sets how many children fit in each row or column, depending on the fill direction or **Order** settings. Set the **Starting with** fill direction to **horizontal** and the UI system uses the grid's initial width to count how many children land in each row. Pick **vertical** and it instead uses the initial height to count how many land in each column.

![Image not found]

**To use a dynamic layout component**

1. Within the [**UI Editor**](ui-editor-using.md), add a **LayoutRow**, **LayoutColumn**, or **LayoutGrid** prefab by choosing **New**, **Element from Prefab** and then picking one of the layout elements.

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

1. Within the [**UI Editor**](ui-editor-using.md), add a **Scrollbox** prefab by clicking **New**, **Element from Prefab**, **ScrollBox**.

This becomes the frame that holds your dynamic content.

1. Attach a **DynamicScrollbox** component to your scroll box component: in the **Properties** pane, choose **Add Component**, **DynamicScrollbox**.

Set **Default Num Elements** to the number of children you want created at the start. This mostly serves previewing a canvas in **Preview** mode, since the real child count comes from a custom component implementing the `UiDynamicScrollBoxDataBus`.

1. Make a child entity carrying an **Image** component by right-clicking your scroll box component in the **Hierarchy** pane and choosing **New**, **Element from Prefab**, **Image**.

This image becomes the prototype that gets cloned and filled with dynamic content.

The **DynamicScrollBox** component asks a bus named `UiDynamicScrollBoxDataBus` how many children the content element ought to have. It also uses a bus named `Ui DynamicScrollBoxElementNotificationBus` to flag when a child is about to appear, which is where you populate that child with dynamic content. To make this work, you build a custom component implementing both buses and add it to the scroll box element.

### EBus Interface

The notification functions below let you talk to other components of your game through the EBus interface.

For more on using the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### UiDynamicScrollBoxDataBus:GetNumElements

Implement this bus to tell a dynamic scroll box how many children to clone.

Returns the number of children that the dynamic scroll box should clone.

**Parameters**
None

**Return**
Number of children to clone.

### Ui DynamicScrollBoxElementNotificationBus:OnElementBecomingVisible

Implement this bus to get notified when a dynamic scroll box's elements are about to appear.

Sends a signal when an element of a dynamic scroll box is about to become visible.

**Parameters**
`entityID` – The entity Id of the element that is about to become visible.
`index` – The index of the element that is about to become visible.

**Return**
None

## First Focus Element

### First Focus Element

Set the **First Focus Element** in the [Canvas Properties](ui-editor-canvas-properties.md) to control which element gets focus the moment a canvas first loads. The **First Focus Element** takes focus on load when no mouse is found. Leave it unset, or have a mouse present, and no element holds focus until the user gives direction input from a keyboard or mouse — at which point focus lands on the element nearest the canvas's top-left corner.

After an element has focus, moving on to other elements is governed by the [navigation properties](ui-editor-components-interactive-properties-navigation.md) set on each interactive component.

## Interactive Components

### Interactive Components

User input is what interactive components react to — a user might click a button or drag a slider, for instance. Tie that response to an action with [Lua scripts](ui-editor-loading-canvases-lua.md) or Script Canvas graphs.

An interactive element simply means an element that has an interactive component on it.

**Topics**
+ [Properties for Interactive Components](ui-editor-components-interactive-properties.md)
+ [Button](ui-editor-components-button.md)
+ [Checkbox](ui-editor-checkbox-components.md)
+ [RadioButton](ui-editor-components-radiobutton.md)
+ [RadioButtonGroup](ui-editor-components-radiobuttongroup.md)
+ [Slider](ui-editor-slider-components.md)
+ [TextInput](ui-editor-components-textinput.md)
+ [ScrollBar](ui-editor-components-scrollbar.md)
+ [ScrollBox](ui-editor-components-scrollbox.md)
+ [Draggable](ui-editor-components-draggable.md)
+ [DropTarget](ui-editor-components-drop-target.md)
+ [Dropdown](ui-editor-components-dropdown.md)
+ [DropdownOption](ui-editor-components-dropdownoption.md)

## Properties for Interactive Components

### Properties for Interactive Components

A common set of properties is shared by all the interactive components, sorted into these categories:
+ [**Input Enabled**](ui-editor-components-interactive-properties-input.md) – Check box or flag governing whether the element accepts interaction.
+ [**Multi-Touch Input Enabled**](ui-editor-components-interactive-properties-multitouch-input.md) – Check box or flag governing whether the element processes multi-touch events. Depends on multi-touch being enabled on the parent UI canvas (on by default).
+ [**States**](ui-editor-components-interactive-properties-states.md) – Settings that govern how the element looks while in the **Hover**, **Pressed**, or **Disabled** states.
+ [**Navigation**](ui-editor-components-interactive-properties-navigation.md) – Settings that govern how the gamepad or arrow keys [navigate between interactive elements](ui-editor-components-firstfocus.md).
+ [**Auto Activate**](ui-editor-components-autoactivate.md) – Check box or flag governing whether the element activates on its own once the player pauses on it.
+ [**Actions**](ui-editor-components-actions.md) – Events triggered by the listed action.

![Image not found]

## Input Enabled

### Input Enabled

On by default, the **Input Enabled** setting governs whether the component can be interacted with.

To get a look at how the interactive element appears in its disabled state, clear the **Input Enabled** setting, then use [Preview mode](ui-editor-previewing-canvas.md) to preview your canvas.

## Multi\-Touch Input Enabled

### Multi-Touch Input Enabled

By default the **Multi-Touch Input Enabled** check box is ticked. It governs whether the component handles every multi-touch event it gets. Clear the check box and the interactable handles only primary touch input events.

If **Handle multi-touch** isn't enabled on the parent UI Canvas component, Lumberyard pays no attention to this setting.

![Image not found]

## Navigation

### Navigation

The **Navigation** group of properties is where you spell out how the arrow keys or gamepad move between interactive elements.

Each interactive element can have navigation set to one of these:
+ **Automatic** – An algorithm works out which interactive elements gain focus when up, down, left, or right is pressed.
+ **Custom** – You hand-pick the interactive elements that gain focus when up, down, left, or right is pressed.
+ **None** – Strips navigation away; with the keyboard or gamepad, the player can't focus this element.

![Image not found]

## States

### States

The **States** group of properties sets how the interactive element and its child UI elements look while the element sits in the **Hover**, **Pressed**, and **Disabled** states.

A visual element's normal look — a visual element being one that carries a visual component such as image or text — comes from that visual component's own properties. Some of those properties, though, can be overridden by an interactive component that's in the **Hover**, **Pressed**, and **Disabled** states.

The **Hover**, **Pressed**, and **Disabled** states each hold a list of **state actions** that define how that state looks and that override the matching property on the visual component:
+ **Color** – An RGB tint
+ **Alpha** – The opacity level
+ **Sprite** – The texture used
+ **Font** – The typeface plus its font effect (on a text component, say)

Each **state action** — **Color**, **Alpha**, **Sprite**, and **Font** — carries a **Target** property naming the visual element it should affect. The choices include the current element, shown as **<This element>**, along with its children and their descendants. The **Target** property lets you pick exactly which visual element to override.

Take the button [prefab](ui-editor-prefabs.md), for example: its top element, named **Button**, has a visual component that sets its color, plus a child element with a text component that sets the button's text (and that text's color). That top element (**Button**) also holds the **Interactable** component. Depending on what you pick from the list, the **color** state action's **Target** can override the color of either the **Button** element or the **Text** element.

![Image not found]

The first time you add an interactive component to an element, it comes with no **state actions**. You add state actions yourself for whichever states you mean to use and adjust.

**To add a state action to a state**

In the [**UI Editor**](ui-editor-using.md), in the **Properties** pane, under the interactive component's name (for example, **Button**), do the following:

1. Under **Interactable**, **States**, hit **Add new element** (the green **+**).

1. Choose one of these from the list: **Color**, **Font**, **Sprite**, **Alpha**.
![Image not found]

**To delete a state action**
+ Next to the state action you no longer want, hit **Remove element** (the red x).

**To clear all state actions from a state**
+ Next to the state you'd like emptied of every state action, hit **Clear container** (the box icon).

## Layout Components

### Layout Components

Just like the other UI components, layout components set the layout properties of your game's interface. To arrange your elements, the UI system offers four layout components: **LayoutColumn**, **LayoutRow**, **LayoutGrid**, and **LayoutCell**. Layout components can also be nested.

**Topics**
+ [LayoutColumn](ui-editor-components-layout-column.md)
+ [LayoutRow](ui-editor-components-layout-row.md)
+ [LayoutGrid](ui-editor-components-layout-grid.md)
+ [LayoutCell](ui-editor-components-layout-cell.md)
+ [LayoutFitter](ui-editor-components-layout-fitter.md)
+ [Nesting Layout Components](ui-editor-components-layout-nesting.md)

**LayoutColumn**
Put the **LayoutColumn** component on an element to turn it into a layout column. As you add children to that column, it hands each one a layout cell. The column scales those cells based both on how many children you've added and on the values the children's own layout cells supply.

**LayoutRow**
Put the **LayoutRow** component on an element to turn it into a layout row. As with the column, the layout row hands each child a layout cell. It scales those cells based both on how many children you've added and on the values the children's own layout cells supply.

**LayoutGrid**
Put the **LayoutGrid** component on an element to turn it into a layout grid, which arranges children into a grid. Unlike the row and column, though, the grid doesn't rely on layout cells; the **LayoutGrid** component's properties set its children's size.

**LayoutCell**
Put the **LayoutCell** component on the children of a layout row or column to tailor how each cell's size is worked out. A layout cell is a programmatic notion whose properties describe a child element's area. Every time you add a child to a layout row or column, that child picks up layout cell properties (not shown in the **UI Editor**) that set the size of its space. Adding the **LayoutCell** component to the child lets you override those calculated properties. For more, see [LayoutCell](ui-editor-components-layout-cell.md).

**LayoutFitter**
Put the **LayoutFitter** component on an element to make it resize itself to fit its content. Use it together with components that supply cell sizing data — text, image (with **ImageType** set to **Fixed**), or layout components (cell, row, column, grid). For more, see [LayoutFitter](ui-editor-components-layout-fitter.md).
