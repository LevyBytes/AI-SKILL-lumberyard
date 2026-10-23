# Debugging PhysX: Debugging PhysX, PhysX Debug Console Variables, Debugging with the ImGui Tool

<a id="source-debugging-physx"></a> <a id="source-debugging-physx-1"></a> <a id="source-physx-debug-console-variables"></a> <a id="source-debugging-with-the-imgui-tool"></a>

The PhysX system gives you the following features for tracking down problems.

**Note**
You have to turn on the [PhysX Debug](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-physx-debug.md) gem first.

**Topics**
+ [PhysX Debug Console Variables](phys-x-debug-console-variables.md)
+ [Debugging with the ImGui Tool](phys-x-debug-console-variables.md)
+ [Debug Options in the PhysX Configuration](debug-options-in-the-phys-x-configuration.md)

### PhysX Debug Console Variables

To debug PhysX problems, type in the console variables below.

Sets your debugging preferences. As a recommended best practice, run this console variable command first thing when you start debugging.

**Example**

```
physx_Debug 1
```

The values you can supply are:
+ `1` – Switches on debug visualizations. Out of the box, this turns on the collision shapes and edges of your PhysX entities.
+ `2` – Switches on every configuration option, which brings up all of the visualization options that are available.
+ `3` – Toggles the proximity-based collider visualization, which has effect on mesh colliders only. See [Physics asset colliders](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-collider.md#physics-asset-colliders).
+ `0` – Switches off debug visualizations.

Toggles a visual culling box frame.

**Example**

```
physx_CullingBox 1
```

Resizes the culling box to **100**. Supply **0** to switch culling off.

```
physx_CullingBoxSize 100
```

Opens a connection to the PhysX Visual Debugger. The PhysX Visual Debugger must already be open before you run this command. See [Debugger Configuration](../debugger-configuration.md).

```
physx_PvdConnect
```

Closes the connection to the PhysX Visual Debugger. The PhysX Visual Debugger must already be open before you run this command. See [Debugger Configuration](../debugger-configuration.md).

```
physx_PvdDisconnect
```

For details, see [Using the Console Window](../../editor/using-the-console-window.md).

### Debugging with the ImGui Tool

Once you're in game mode, the immediate mode graphical user interface (**ImGui**) tool lets you adjust the PhysX debug settings.

**Note**
Reaching this tool requires the ImGui gem to be enabled. For details, see [Enabling Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-using-project-configurator.md).

**To debug with the ImGui tool**

1. Press **Ctrl+G** to drop into gameplay mode.

1. Press the **Home** key to bring up the **ImGui** tool. A **PhysX Debug** menu shows up beneath the **Perspective** viewport.

1. Click **PhysX Debug**.
**Example**
Illustration: PhysX Debug menu in gameplay mode. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/debugging-physx.md)).

1. The changes available to you are as follows.

   | Setting | Description |
   | --- | --- |
   | **Debug visualizations** | Turns on debug visualization mode, the same as the `physx_Debug 1` console variable. |
   | **Visualize Colliders** | Shows colliders, the same as the `physx_Debug 3` console variable. |
   | **Culling** | **Wireframe** draws wireframes in the viewport; the **Size** slider sets their size, best kept small to avoid performance problems. |
   | **Collisions** | Debugs collision types: **Shapes**, **Edges**, **F Normals**, **Aabbs**, **Axis**, **Compounds**, **Static** and **Dynamic**. |
   | **Body** | Debugs body types: **Axes**, **Mass Axes**, **Linear Velocity** and **Angular Velocity**. |
   | **Contact** | Debugs contact types: **Point** and **Normal**. |
   | **Character** | Debugs characters: **Joint Limits**, **Mbp Regions** and **Actor Axes**. |
   | **PhysX Color Mappings** | Your preferred color mappings. |
   | **Enable/Disable all settings** | Turns every debug setting on or off, the same as `physx_Debug` with `3` or `0`. |
   | **PhysX Scale** | Slider that scales the debug display. |
