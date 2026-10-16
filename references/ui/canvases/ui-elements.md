# UI Elements: Ui Elements, Using And Creating Ui Prefabs, Setting Canvas Size In Preview, Rulers And Guides ..., Overview, UI Elements

<a id="source-ui-elements-using-and-creating-ui-prefabs-setting-canvas-size-in-preview-rulers-and-guides-"></a> <a id="source-overview"></a> <a id="source-ui-elements"></a> <a id="source-ui-elements-1"></a>

A UI element is an entity you can hang several components on. You might begin with an empty element and bolt on components such as a button, image, slider, or text. Alternatively, you can [add an existing pre-fabricated (prefab) element](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-prefabs.md)—a scroll box, say, which already has its components attached. Building your own prefab elements is also an option.

The two required components below are added to every UI element on its own:
+ The **Element** component carries the element's **Id** and offers the choice to begin in a disabled state.

By default the **Start enabled** option is on. Clear it to have the element start disabled in the game. A disabled element can't be seen or interacted with by the player, nor can its children, but this has no bearing on how the element looks in the **UI Editor**'s viewport.
+ The **Transform2D** component sets the element's position, spacing, and size relative to its parent (be that parent the canvas or another element). For more, see [Transform2D Component](../components/transform2d-component.md).

Choosing the **Editor Only** option confines that element and its children to the **UI Editor** alone. So when the launcher, the game, or **Preview** mode in the **UI Editor** renders a UI canvas, elements flagged **Editor Only**—and their children—stay hidden.

**Editor Only** elements come in handy while authoring a UI canvas when you want extra info or visuals that show only during editing. You might, for instance, drop in a UI mockup image of the planned final canvas and flag it **Editor Only** so it appears only while editing. Whoever authors the canvas can then use the image as a placement and configuration guide.

**Note**
Referring to an **Editor Only** element at runtime, from script or code, doesn't work. **Editor Only** elements may reference other **Editor Only** elements. A reference to an **Editor Only** element from one that isn't **Editor Only** triggers an error and possibly undefined behavior.

Each UI element may also carry one [visual component](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-visual.md) (image or text), one [interactive component](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-interactive.md) (button, check box, scroll box, slider, or text input), and one [layout component](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-layout.md) (layout column, layout row, or layout grid). The [remaining components](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-other.md) are the mask and fader, and a UI element can attach either or both.

For every procedure below, manage your UI elements from the **UI Editor**.

**Managing UI Elements in the UI Editor**

| Task | Steps |
| --- | --- |
| To find an element | From the UI Editor menu, choose Edit and then Find Elements, or press Ctrl+F. For more, see [Searching for UI Elements](../editor/searching-for-ui-elements.md). |
| To create an element | From the UI Editor toolbar, click New and then Empty element. It shows up in the Hierarchy pane and viewport. |
| To move, rotate, or resize an element | Select it, then click the **Move**, **Rotate**, or **Resize** tool on the toolbar. Turn on **Snap to grid** to change elements in steps. |
| To copy an element | Right-click it in the Hierarchy pane or viewport and choose Copy. |
| To nudge an element | To nudge, or shift, an element a pixel at a time, select it and click the Move tool. The arrow keys nudge in the chosen direction. Hold Shift while pressing an arrow key to nudge 10 pixels at a time. |
| To paste a copied element | Right-click anywhere in the Hierarchy pane or viewport and choose Paste. With an element selected, the Paste as sibling and Paste as child options show up. |
| To delete an element | Right-click it in the Hierarchy pane or viewport and choose Delete. |
| To hide an element | Click the eye icon (just right of the element name) in the **Hierarchy** pane or viewport. Click it again to bring the element back. When you hide or show an element, these behaviors apply: |
| To hide all elements | To hide them all, deselect everything and then click the eye icon in the top row of the Hierarchy pane. |
| To prevent selection of an element in the viewport | Click the padlock icon to the right of the element name in the Hierarchy pane. Only that one element becomes unselectable; its children stay selectable. |
| To prevent selection of all elements in the viewport | Deselect everything (click an empty spot in the Hierarchy pane) and then click the padlock icon in the top row of the Hierarchy pane. |
| To rename an element | Double-click it in the Hierarchy pane, type the new name, and press Enter. |
| To nest an element | Select it in the Hierarchy pane and drag it onto the parent element. |
| To change the element draw order | Drag elements up or down in the Hierarchy pane. Drawing runs from the top of the hierarchy list down, so elements lower in the list render in front of those higher up. |

**Topics**
+ [Configuring UI Anchors and Offsets](../editor/configuring-ui-anchors-and-offsets.md)
+ [Scaling to Device Resolutions](../editor/scaling-to-device-resolutions.md)
+ [Using and Creating UI Prefabs](../editor/using-and-creating-ui-prefabs.md)
+ [Searching for UI Elements](../editor/searching-for-ui-elements.md)
