# Dropdown: Dropdown, Dropdownoption, Droptarget, Dynamic Components ..., Overview, Dropdown

<a id="source-dropdown-dropdownoption-droptarget-dynamic-components-"></a> <a id="source-overview"></a> <a id="source-dropdown"></a> <a id="source-dropdown-1"></a>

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
+ Within the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), pick **New**, **Element from Slice Library**, **Dropdown**.

**To edit a Dropdown component**
In the **Properties** pane of the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), open **Dropdown** and set the following as needed:
**Interactable**
Refer to [Properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-interactive-properties.md) for editing the shared interactive component settings.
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
