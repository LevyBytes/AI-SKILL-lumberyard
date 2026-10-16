# Sprite Editor: Sprite Editor

<a id="source-sprite-editor"></a> <a id="source-sprite-editor-1"></a>

Use the **Sprite Editor** to set up these sprite configurations:
+ Border values for [sliced image types](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-component-9-sliced.md)
+ [Sprite sheets](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-component-sprite-sheets.md)

The **Sprite Editor** launches from the **Image** component's properties.

**To open the Sprite Editor**

1. Open the **UI Editor** as described in the preceding section.

1. Choose the ellipsis button beside **Sprite path** and pick the sprite file.

1. Just right of **Sprite path**, click the arrow icon.

The **Sprite Editor** offers these features:
+ **Sprite viewport** – Shows the sprite image.
+ **Border manipulators** – Establishes the border properties used by sliced image types. Drag the dotted lines, known as manipulator positions, to adjust the borders. Moving them updates the matching **Border Properties** values.
+ **Properties**
  + **Image resolution** – The image's size.
  + **Alias** – A brief note describing what the cell represents. This makes sprite-sheet index values easier to read, and you may reuse the same alias string across multiple sprite sheet cells.
  + **Top**, **Bottom**, **Left**, **Right** – How many pixels in from each respective edge the sliced region begins.
+ **Configure Spritesheet** – Shown only for sprites not yet set up as a sprite sheet. See [Configuring Sprite Sheets](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-component-sprite-sheets.md) for more.
