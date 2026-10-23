# Using The Menu Bar: Using The Menu Bar, Using the Menu Bar, File, Edit

<a id="source-using-the-menu-bar"></a> <a id="source-using-the-menu-bar-1"></a> <a id="source-file"></a> <a id="source-edit"></a>

****

| --- |
| This topic references tools and features that are [legacy]. To work with legacy tools in Lumberyard Editor, turn off the [CryEntity Removal gem] by way of the [Project Configurator] or the [command line]. For more on legacy features, see the [Lumberyard Legacy Reference]. |

Lumberyard Editor's main menu bar opens up the features and tools for designing, running, and deploying your game, plus working with outside tools and tracking down online information. You can get at the available features and tools through the menus, the toolbar buttons, or the keyboard. Pause over a button to see its tool tip. Several editors and tools come with keyboard shortcuts. For the full list, see [Using Keyboard Shortcuts](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-shortcut-keys.md).

Illustration: Lumberyard Editor main menu bar. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-menus.md)).

These are the categories of features and functionality on the main menu bar.

****

| Menu Item | Description |
| --- | --- |
| File | Handle your level and project resource files along with other file management tools. |
| Edit | Pick objects in your level and change them. |
| Game | Run operations affecting the whole game. |
| Tools | Open an assortment of editors and specialty tools. |
| AWS | Configure Amazon Web Services and handle your profile. |
| Help | Find details about this Lumberyard version and how to work with it. |

### File

Through the **File** menu you handle your game project—opening and saving level files, viewing a log file, and editing your project's settings.

Illustration: Lumberyard Editor File menu ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-menus.md)).

****

| File Menu Item | Description |
| --- | --- |
| New | Build a fresh level. For more information, see [Creating a New Level](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/level-create.md). |
| Open | Move to a different level within your project. |
| Open Recent | Reopen a level you had open lately. |
| Save | Write your edits into the level file. |
| Save as | Make a copy of the current level under a fresh name. |
| Save Level Resources | Refresh every asset with the edits made in the open level. |
| Save Level Statistics | Write the open level's statistics out to an .xml file. |
| Save Modified External Layers | Write out only those external layers changed since the previous save. |
| Project Settings | Open additional file management tools: **Switch Projects** and **Configure Gems** both open the Project Configurator; **Deployment Tool** opens the editor and console for choosing a deployment platform. |
| Show Log File | Display the log file holding all console text in a .log file within the project's directory. |
| Upgrade Legacy Entities | Open the Legacy Converter tool to turn your legacy entities into components editable in Lumberyard Editor. For more information, see [Converting Entities with the Legacy Converter](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-data-converter.md). |
| Exit | Quit Lumberyard Editor. The prompt lets you save anything changed since the previous save. |

### Edit

Through the **Edit** menu you select and work with objects—undoing and redoing actions, and selecting and hiding objects.

Illustration: Lumberyard Editor edit menu ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-menus.md)).

****

| Edit Menu Item | Description |
| --- | --- |
| Undo | Roll back the most recent action. |
| Redo | Reapply the most recent action. |
| Duplicate | Make a copy of the selected object |
| Delete | Take the selected object out of the level while its base object stays available in the Asset Browser. |
| Select All | Mark every visible, unlocked object as selected so you can change or apply settings. |
| Deselect All | Drop focus from whatever objects are presently selected. |
| Next Selection Mask | Move to the next selection mask. |
| Invert Selection | Flip the selection from the currently chosen objects over to the rest of the available ones. |
| Hide Selection | Mark the selected object invisible. |
| Show Selection | Mark the selected object visible. |
| Show Last Hidden | Undo the visibility change on the most recently hidden object. |
| Unhide All | Mark every invisible object visible. |
| Group | Treat several selected objects as one set you can manipulate and modify; the viewport draws a green box around them. |
| Modify | Open a submenu of actions. See the [Modify](group.md) section. |
| Lock Selection | Mark the selected object frozen; frozen objects can't be edited. |
| Unlock All | Make every frozen object editable again. |
| Rename Object(s) | Brings up a dialog box for entering a new name. Rename several objects together and each one gets a number appended. |
| Set Object(s) Height | Brings up a dialog box for entering a height (in meters) over the terrain. |
| Editor Settings | See the [Editor Settings](group.md) section. |
