# Asset Browser: Context Menu Operations, Finding a Slice in the Asset Browser from the Viewport, Filtering

<a id="source-context-menu-operations"></a> <a id="source-finding-a-slice-in-the-asset-browser-from-the-viewport"></a> <a id="source-filtering"></a>

Right-clicking any asset in the **Asset Browser** brings up a context menu. You'll see these entries:
+ **Open with associated application** – Launches the file in whatever default application you've designated. If you set Photoshop for `.tiff` files, for example, the file opens there.
+ **Open in Explorer** – Brings the asset up in Windows Explorer.
+ **Copy Name To Clipboard** – Puts the asset's name on the clipboard.
+ **Copy Path To Clipboard** – Puts the asset's path on the clipboard.
+ **Edit Texture Settings** – Loads the asset into the Texture Settings Editor. See [Texture Settings Editor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/texture-settings-editor.md) for more.

**Note**
Certain files can also be opened in the Lumberyard tool that suits them — `.lua` files in the **Lua Editor**, for instance.

Illustration: Right-click context menu for assets in the Asset Browser ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-browser-intro.md)).

**FBX Files**
A handful of files — `.fbx` files among them — carry an extra **Edit Settings** entry that brings up the **FBX Settings** tool. See [Customize FBX asset export with FBX Settings](../../fbx/customize-fbx-asset-export-with-fbx-settings.md) for more.

Illustration: Right-click context menu for an .fbx file in the Asset Browser. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-browser-intro.md)).

**Slices**
Slices come with these extra entries:
+ **Set Dynamic Slice** – Produce a runtime form of a slice. See [Working with Dynamic Slices](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/dynamic-slices-what-is.md) for more.
+ **Unset Dynamic Slice** – Take away a dynamic slice.
+ **Open in Slice Relationship View** – Lay out the slice's dependencies and dependent members in a tree.
**Example**

Pictured below is the **Slice Relationship View** for the Starter Game's **Maze_Decor_Interior** slice. See [Working with Slices](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slices.md) for more.
Illustration: Slice Relationship View dialog box. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-browser-intro.md)).

**Source Control**
With source control turned on, these extra entries show up:
+ **Check Out** – Check the file out of source control.
+ **Undo Check Out** – Reverse a check out on the file.
+ **Get Latest Version** – Pull down the newest version of the file.
+ **Add To Source Control** – Place the file under source control.
Illustration: Right-click context menu in the Asset Browser with source control enabled. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-browser-intro.md)).

### Finding a Slice in the Asset Browser from the Viewport

Inside the viewport, right-click a slice or slice entity and pick **Find slice in Asset Browser**. The **Asset Browser** then jumps to the matching slice.

Illustration: Right-click the context menu in the viewport to locate a slice in the Asset Browser . ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-browser-intro.md)).

### Filtering

What shows up in the **Asset Browser** can be narrowed by file name, by asset type, or by both together.

**To filter your assets**

1. Click the filter icon at the top right of the **Asset Browser**.

1. Tick one or more asset types.
Illustration: Filter assets by type in the Asset Browser. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-browser-intro.md)).

1. For a file-name filter, type your search terms into the search bar.

The filter runs dynamically, so the results refresh while you type.
Illustration: Type search terms into the Asset Browser's search bar. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-browser-intro.md)).

1. To clear what you've picked, open the **Filter by** drop-down menu and click **Reset** or **Clear**.

Search also brings these behaviors:
+ Handles several words at once, running an `and` search across assets and directories that hold every term in any order.
+ Ignores letter case.
+ Surfaces product assets matching the search string.
+ Surfaces source assets that both match the search string and have at least one valid product.
+ Surfaces directories that match the search string and hold at least one valid product. For each directory shown, every product within it and its subdirectories is shown too.


Prerequisites: [owning Asset Browser context](drag-and-drop.md).
