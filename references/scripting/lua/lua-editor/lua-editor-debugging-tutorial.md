# Lua Editor: Lua Editor, Tutorial: Using Lua Editor for Debugging with Lumberyard Editor

<a id="source-lua-editor"></a> <a id="source-lua-editor-1"></a> <a id="source-tutorial-using-lua-editor-for-debugging-with-lumberyard-editor"></a>

****

| --- |
| This is a [preview] feature and may still change.  |

The Lumberyard Lua Editor (Lua IDE) gives you a friendly integrated development environment (IDE) for writing, debugging, and editing the Lua scripts behind a new or expanded game. Although Lua Editor runs on its own, you can also launch it straight from Lumberyard Editor by way of the Tools menu.

### Tutorial: Using Lua Editor for Debugging with Lumberyard Editor

Walking through this tutorial, you build a sample level in the **SamplesProject** project, place a component entity carrying a Lua script component, then open that script in Lua Editor and try out a few debugging steps on it.

**Debugging Lua scripts using Lua Editor**

1. Using Project Configurator, make **SamplesProject** your default project.

1. Within Lumberyard Editor, start a fresh level by doing *one* of these:
   + From the **Welcome to Lumberyard Editor** window, choose **New level**
   + Choose **File**, then **New**
   + Hit **Ctrl+N**

1. Name the level in the **New Level** dialog box, then choose **OK**.

1. Within **Asset Browser**, open up **SamplesProject**, **Objects**, and **SamplesAssets**.

1. Pull **mover_display_smooth.cgf** onto the perspective viewport.

1. Over in **Entity Inspector**, choose **Add Component**, followed by **Scripting**, **Lua Script**.

1. Find the **Lua Script** component inside the **Entity Inspector** window, then choose the **Pick Lua Script** button sitting beside the empty **Script** field.

1. Within the **Pick Lua Script** window, open up **SamplesProject**, **Scripts**, and **Components**.

1. Choose **ConstantRotation.lua**, then choose **OK**.

1. Inside the **Lua Script** component, choose the **Open in Lua Editor** button so that Lua Editor launches.

Since the debugging features run over network sockets, you have to connect Lua Editor to whatever target is running the script before debugging can begin. For this tutorial, the target you connect to is Lumberyard Editor.
**Note**
The connection is handled through [GridHub](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gridhub-intro.md), Lumberyard's central hub for debugging connections. GridHub launches on its own whenever Lua Editor starts, and it has to keep running in the background so that Lua Editor can locate targets to connect to.

1. On the Lua Editor toolbar, choose **Target: None**, then choose **Editor(*ID*)** so that Lumberyard Editor becomes the target.
**Note**
For the next handful of steps, you might have to widen the Lua Editor window before the toolbar buttons are visible.

1. On the Lua Editor toolbar, keep **Context** on its **Default** value for the debugging context. That default suits debugging component entity scripts, which is exactly what this tutorial uses. The **Cry** context choice is meant for debugging legacy scripts, such as those tied to Cry entities or the Game SDK.

1. Once Lua Editor and Lumberyard Editor are connected, the **Debugging** icon goes green:

Choose **Classes** under **Class Reference** to list the Lua libraries that are available. The same works for **EBuses** and **Globals**.
**Note**
Only the default context and component entity scripts have the class reference feature active. It stays inactive in the Cry context, which is kept purely for backward compatibility.

Once connected, you can halt a script's execution wherever you place breakpoints.

1. On the Lua Editor toolbar, choose the **Breakpoints** icon to bring up the **Breakpoints** window.

1. Within Lua Editor, click whichever line numbers you want inside the `constantrotation.lua` script, dropping a breakpoint at each. As you place them, every breakpoint's line number and script path appears in the **Breakpoints** window.

1. Within Lumberyard Editor, hit **Ctrl+G** to launch the game, or choose the **Simulate** icon beneath the viewport to turn on game simulation and run scripts. Lua Editor comes up with a yellow marker resting on the first breakpoint it reaches.

Once execution stops at a breakpoint, the **Lua Locals**, **Stack**, and **Watched Variables** panes have more to show.

1. Choose the **Stack** icon to bring up the **Stack** window.

1. Choose the **Lua Locals** icon to list the local Lua variables.

1. Choose the **Watched Variables** icon to open the **Watched Variables** window, where you name the variables you want to watch.

1. Tap **F11** a few times to walk through the code. Watch how the **Stack**, **Lua Locals**, and **Watched Variables** windows update.
**Tip**
If it helps, float or dock any of these windows.

1. Choose **Debugging** to detach from the debugger.

1. Within Lumberyard Editor, hit **Esc** so the game stops.
