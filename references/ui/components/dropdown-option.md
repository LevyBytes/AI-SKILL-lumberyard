# DropdownOption: DropdownOption

<a id="source-dropdownoption"></a> <a id="source-dropdownoption-1"></a>

Add the **DropdownOption** component to an element to turn it into one of the choices in a drop-down menu. A few things to keep in mind when using the **DropdownOption** component:
+ The **DropdownOption** works together with the **Dropdown** component on an element.
+ The **DropdownOption** needs an interactive component, usually a **RadioButton** component, so that only one choice can be active in the drop-down menu at a time.
+ Its child elements usually carry the **Text** component, which shows up once the option is selected.

For an in-game example of a finished canvas using the **DropdownOption** component, open the level UiFeatures in the SamplesProject project. Hit **Ctrl+G** to enter play, then go to **Components**, **Interactable Components**, **Dropdown**, **Using UI Components and Dropdowns**. Hit **Esc** to leave the game.

To open this same canvas in the **UI Editor**, head to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Dropdown` directory and open the `UsingUi.uicanvas` file. That canvas shows a drop-down menu paired with a scroll box, image, check box, slider, and radio buttons.

**To edit a DropdownOption component**
In the **Properties** pane of the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), open **DropdownOption** and set the following as needed:
**Interactable**
Refer to [Properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-interactive-properties.md) for editing the shared interactive component settings.
**Elements, Owning Dropdown**
Pick an element from the list that holds the **DropdWown** component. This is the element that gets updated when this option is chosen.
**Elements, Text Element**
Pick an element from the list that shows the text for this option. That text appears on the owning drop-down menu once this option is selected (as long as the menu has a **Text Element** set).
**Elements, Icon Element**
Pick an element from the list that shows the icon for this option. That icon appears on the owning drop-down menu once this option is selected (as long as the menu has an **Icon Element** set).
