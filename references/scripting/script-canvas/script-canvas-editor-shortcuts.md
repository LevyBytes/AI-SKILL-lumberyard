# Script Canvas Editor Shortcuts: Script Canvas Editor Shortcuts, Mouse Shortcuts

<a id="source-script-canvas-editor-shortcuts"></a> <a id="source-script-canvas-editor-shortcuts-1"></a> <a id="source-mouse-shortcuts"></a>

The keyboard shortcuts available in the Script Canvas editor are listed in the table below.

****

| Key Combination | Action | Description |
| --- | --- | --- |
| Arrow Keys | Scroll graph | Pans the graph left, right, up, or down. |
| Ctrl+C | Copy | Puts the chosen nodes and their wiring on the clipboard. |
| Ctrl+V | Paste | Drops clipboard nodes and their wiring into the current graph. |
| Ctrl+D | Duplicate | Clones the chosen nodes within the current graph, which amounts to a Ctrl+C followed by Ctrl+V. |
| Ctrl+Left Arrow | Select inputs | Grabs every node feeding the input pins of the node you have selected. |
| Ctrl+Right Arrow | Select outputs | Grabs every node fed by the output pins of the node you have selected. |
| Ctrl+Up Arrow | Select connected nodes | Grabs every node wired to the node you have selected. |
| ESC | Clear selection | Drops the current node selection. |
| Ctrl+Shift+P | Screenshot | Captures the region around the selected nodes to the clipboard; with nothing selected, it captures the whole active graph instead. |
| Shift+Left Arrow | Align left | Lines the selected nodes up along a left edge. |
| Shift+Right Arrow | Align right | Lines the selected nodes up along a right edge. |
| Shift+Up Arrow | Align top | Lines the selected nodes up along a top edge. |
| Shift+Down Arrow | Align bottom | Lines the selected nodes up along a bottom edge. |
| Ctrl+Alt+M | Add comment | Drops in a new comment built from the default comment preset. See [Creating Comment and Group Presets](creating-comment-and-group-presets.md) about presets. Note: NVIDIA's GeForce Experience overlay binds this same hotkey by default for toggling the microphone, which can clash. |
| Ctrl+Shift+G | Group selection | Bundles the selected graph nodes using the default node group preset. See [Creating Comment and Group Presets](creating-comment-and-group-presets.md) about presets. |
| Ctrl+Shift+H | Ungroup | Breaks apart the group you currently have selected. |
| Ctrl+Number_Key | Create bookmark | Saves the present view as a bookmark tied to the number key you chose. Pick a number already taken by a bookmark or bookmark-enabled group and you'll be asked whether to reassign it. See [Adding Bookmarks for Script Canvas](adding-bookmarks-for-script-canvas.md) for more on bookmarks, and [Grouping Nodes](grouping-nodes/creating-and-managing-node-groups.md) on enabling groups as bookmarks. |
| Number_Key | Jump to bookmark | Snaps to the bookmark tied to the key you press. |
| Ctrl+Plus Sign (+) | Zoom in | Magnifies the graph. |
| Ctrl+Minus Sign (-) | Zoom out | Shrinks the graph. |
| Ctrl+Shift+Up Arrow | Zoom to selection | Frames the view on whichever nodes are currently selected. |
| Ctrl+Shift+Down Arrow | Show entire graph | Fits the whole graph on screen, zooming out far enough to show every node. |
| Ctrl+Shift+Left Arrow | Show start of chain | Frames the view on nodes that take no input and reach the selected node through their outputs. |
| Ctrl+Shift+Right Arrow | Show end of chain | Frames the view on nodes that produce no output and reach the selected node through their inputs. |
| Ctrl+K, Ctrl+C | Comment out selected nodes | Comments out the chosen nodes and grays them; commented-out nodes skip runtime yet remain at edit time. |
| Ctrl+K, Ctrl+U | Uncomment selected nodes | Restores the chosen nodes from a commented-out state. |

**Note**
If a shortcut seems dead, some other process running in the background may have claimed that key combination. It's worth checking the [forums] to see whether others hit the same snag.

### Mouse Shortcuts

The shortcuts below rely on the mouse, or on the keyboard together with the mouse.

****

| **User Action** | **Result** | **Description** |
| --- | --- | --- |
| Alt+Left Click node | Disconnect and delete a single node or group | Unwires and removes whichever node or group you clicked. |
| Alt+Left Click connection | Delete a connection | Removes the clicked connection from the active graph. |
| Alt+Left Click slot | Delete connections | Removes every connection on the clicked slot from the active graph.  Make sure the connections you mean to remove are highlighted first when you press **Alt+Left Click**, or you risk deleting the node by mistake. |
| Middle Mouse Button (Scroll Wheel) Click graph tab | Close graph | Shuts the open graph belonging to the tab you clicked. If that graph has unsaved changes, you'll be asked to save first. |
| Scroll mouse wheel | Zoom the graph | Magnifies or shrinks the graph. |
