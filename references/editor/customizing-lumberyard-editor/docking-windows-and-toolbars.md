# Customizing Lumberyard Editor

<a id="source-customizing-lumberyard-editor-using-the-top-toolbar-lumberyard-asset-file-types"></a> <a id="source-overview"></a> <a id="source-customizing-lumberyard-editor"></a> <a id="source-customizing-lumberyard-editor-1"></a> <a id="source-docking-windows-and-toolbars"></a> <a id="source-customizing-toolbars-and-menus"></a> <a id="source-changing-preferences"></a>

Tailor your workspace by rearranging how windows and tools dock, choosing which toolbars and menus show, and tweaking the global editor settings.

**Note**
To resize the toolbar icons, open the `Editor.cfg` file and set a value for the `ed_toolbarIconSize` parameter. Out of the box, the toolbar icon size sits at `0` (32 pixels).

**Topics**
+ [Docking Windows and Toolbars](docking-windows-and-toolbars.md)
+ [Customizing Toolbars and Menus](docking-windows-and-toolbars.md)
+ [Changing Preferences](docking-windows-and-toolbars.md)

### Docking Windows and Toolbars

Pull a window or toolbar across an interface element, or toward the editor's outer edges, and docking targets appear to mark where docking can happen. A target shows for each of the pane's four quadrants—top, bottom, left, and right. Docking works against any open pane, no matter whether it's already docked, floating as a tab, or split into a column or row.

**To split a row or column**
Drop the window or toolbar onto a docking target, and the row or column splits.

Illustration: Split the column into two panes ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-customizing.md)).

**To dock a window or toolbar as a tab**
For a tabbed dock, release it over the docking target at the pane's center.

Illustration: Dock the window into a tabbed view ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-customizing.md)).

**To dock a window or toolbar to the editor window**
To attach it to the editor window itself, release it on the outer docking target. A fresh column appears beside the existing one.

Illustration: Dock the window to the editor window and create a new column ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-customizing.md)).

**To undock a window or toolbar**
To pull one loose, grab the title bar and drag the selection window clear. Stay off the docking targets so you don't redock it by mistake. A short delay before a target activates helps guard against accidental docking. Another route: right-click the title bar and pick **Undock**.

Illustration: Undock the window from the tabbed view ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-customizing.md)).

**To prevent a window from docking**
To keep a window from docking, hold **Ctrl** down as you move it.

**To snap windows**
To snap a window into place, bring it near a stationary window. Snapping responds along the pane's top, bottom, left, and right edges.

### Customizing Toolbars and Menus

Toolbars and menus can carry your personal stamp too.

**To customize preset toolbars or create custom toolbars and menus**

1. Right-click the top toolbar and choose **Customize**.

1. Within the **Customize** window, under **Toolbars**, create, rename, and delete your custom toolbars and menus, or restore them to their default settings.
Illustration: Toolbars tab in the Customize window ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-customizing.md)).

1. On the **Commands** tab, drag and drop menu commands onto whichever menu category you like.
Illustration: Commands tab in the Customize window ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-customizing.md)).

### Changing Preferences

Adjust the default settings to shape the editor's appearance and behavior.

**To customize the look and features of Lumberyard Editor**
+ In Lumberyard Editor, choose **Edit**, **Editor Settings**, **Global Preferences**.
Illustration: General Settings tab in the Preferences window ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-customizing.md)).
