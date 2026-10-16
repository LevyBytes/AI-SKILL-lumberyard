# Sprite Sheets: Sprite Sheets

<a id="source-sprite-sheets"></a> <a id="source-sprite-sheets-1"></a>

An image can be set up to act as a sprite sheet.

A sprite sheet packs several distinct images—icons, buttons, and other UI assets, for instance—into one combined image. Keeping every image in its own file works too, but a sprite sheet brings a few benefits:
+ Faster performance – Lumberyard reads a single image off disk for the whole set of assets rather than fetching many of them individually. Pulling lots of separate images means lots of hard-drive seeks, which is costly.
+ Workflow improvements – With a multi-frame animation, say, juggling one image that holds every frame beats wrangling a pile of separate files. That streamlines editing and similar tasks.

Asset management gets simpler in other ways too. You might, for example, keep all your buttons in a single `mainmenu_ui_assets_spritesheet.png` instead of a string of files like `mainmenu_button1.png`, `mainmenu_button2.png`, and so on.

**Example**
The image below holds 12 walking images laid out in one row.

In the procedure that follows, you split that image into 12 columns while setting up the sprite sheet. After that you can pick which slice of the image your **Image** component shows.

**To configure an image as a sprite sheet**

1. Within the [Sprite Editor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-sprite-editor.md), click **Configure Spritesheet** at the bottom-left corner.

The **Configure Spritesheet** view adds two new panels, **Configure Spritesheet** and **Select cell**.

1. Type in how many rows and columns you want. For the walking images example that's 12 columns and 1 row. These figures slice the sprite into an even grid, assuming every cell of the sprite sheet shares the same (uniform) dimensions.

1. Over in the **Select cell** panel, click a cell to choose it and bring up its properties.

1. For slice scaling on individual cells, drag the dotted guides to wherever you want them. The **Top**, **Bottom**, **Left**, and **Right** values refresh on their own to match the new positions.

For more about slice scaling, see [Sliced Image Type](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-component-9-sliced.md).

1. Click **Save** to keep your edits and close the **Sprite Editor**, or click **Cancel** to discard them and close it.

1. To pin down which sprite sheet cell you want to use, set the right **Index** number in the **Image** component properties.

The **Sprite Editor** numbers the indices across the sprite sheet rows and columns, left to right and then top to bottom, beginning at 0 (zero).

Any **Alias** you set in the **Sprite Editor** properties shows up alongside the index numbers as well.

Whatever cell you picked then shows up in the **UI Editor** viewport.
