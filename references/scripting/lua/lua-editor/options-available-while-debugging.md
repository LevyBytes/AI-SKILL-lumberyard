# Lua Editor: Options Available While Debugging, Maintaining Separate Search Results, Editing, Perforce Integration

<a id="source-options-available-while-debugging"></a> <a id="source-maintaining-separate-search-results"></a> <a id="source-editing"></a> <a id="source-perforce-integration"></a>

This table lists the options you commonly reach for while debugging.

****

| **Icon** | **Action** | **Keyboard Shortcut** | **Description** |
| --- | --- | --- | --- |
|  | Run in Editor | Alt+F5 | Runs inside Lumberyard Editor. |
|  | Run on Target | Ctrl+F5 | Pushes the script over to the connected target and runs it there. |
|  | Run/Continue | F5 | Starts the current script, or resumes it. |
|  | Step Into | F11 | Drops into the function being called on this line. |
|  | Step Out | Shift+F11 | Leaves the function currently being executed. |
|  | Step Over | F10 | Passes over the function being called on this line. |
|  | Toggle Breakpoint | F9 | Switches a breakpoint on this line on or off. |

### Maintaining Separate Search Results

Beyond the ordinary search, the **Find** feature can keep the results of four separate searches apart.

**To maintain separate search results**

1. Choose the **Find** icon or hit **Ctrl+F** to run searches across the file that is currently open, or across every open file.

1. Ahead of running a search, pick **Find 1**, **Find 2**, **Find 3**, or **Find 4** to set which window the results land in. The four tabbed windows let you hold four sets of search results apart from each other. Results already shown in the other windows stay put.

1. Jump straight to the code line where a result was found by double-clicking that line in the search results.
**Note**
Within Lua Editor Preview, the line number in the **Find Results** window is off by one from the line number in the script pane.
**Tip**
If it suits you, the **Find Results** window can also be docked or floated.

### Editing

Several scripts can be open in Lua Editor at once, each in its own editor tab. On top of the usual text-editing tools, the editor adds features that come in handy when editing source code.

This table lists the options you have while editing and debugging.

****

| **Action** | **Keyboard Shortcut** |
| --- | --- |
| Comment selected block | Ctrl+K |
| Copy | Ctrl+C |
| Cut | Ctrl+X |
| Find | Ctrl+F |
| Find in open files | Ctrl+Shift+F |
| Find next | F3 |
| Fold source functions | Alt+0 |
| Go to line | Ctrl+G |
| Paste | Ctrl+V |
| Quick find local | Ctrl+F3 |
| Quick find local reverse | Ctrl+Shift+F3 |
| Redo | Ctrl+Y |
| Replace | Ctrl+R |
| Replace in open files | Ctrl+Shift+R |
| Select all | Ctrl+A |
| Select to brace¹ | Ctrl+Shift+] |
| Transpose lines down | Ctrl+Shift+Down Arrow |
| Transpose lines up | Ctrl+Shift+Up Arrow |
| Uncomment selected block | Ctrl+Shift+K |
| Undo | Ctrl+Z |
| Unfold source functions | Alt+Shift+0 |

¹ Select to brace picks out the block sitting between a pair of braces. To use it, first put the cursor right beside the block's opening or closing brace.

### Perforce Integration

Lua Editor ships with Perforce integration. Opening a file out of your Perforce environment makes Lua Editor report that file's status at the upper right of the text editing window.

The **Source Control** menu provides **Check Out/Check In** functionality.


Prerequisites: [owning section or bus context](lua-editor-debugging-tutorial.md).
