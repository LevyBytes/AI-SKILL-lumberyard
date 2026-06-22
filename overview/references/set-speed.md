# Set Speed, Set Sun Latitude, Set Sun Longitude, Enabling A Firewall ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Set Speed; Set Sun Latitude; Set Sun Longitude; Enabling a Firewall; Setting up Amazon Lumberyard; Using the Perforce Plugin with Lumberyard; Set Wind Direction; Adding Sun Rays; Adding Cascaded Sun Shadows; Setting Nighttime Atmospheric Effects; Setting Moon Parameters; Changing Skybox Parameters; Setting a Day\-Night Cycle; Creating Time of Day Sky Effects; Setting Dawn and Dusk Effects; Console Variable Tutorial; Working with Amazon Lumberyard systems APIs; Copying and Moving Terrain Areas.

## Set Speed

### Set Speed

Sets the multiplier on how fast the current time of day advances, measured in hours per second.

For instance, set it to `0.0` and automatic time progression halts, though you're still free to move the time by hand with the **Set Time** node.

Set it to `1.0` and a full time-of-day cycle plays out in 24 seconds.

**Note**
For pacing that resembles real-world time, use a value of `0.0003`.

**Contents**
+ Inputs
+ Outputs

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Speed | Number | The speed multiplier that determines how quickly the time of day changes. Default value: `0` Valid values: `0.0` to `100.0` |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Set Sun Latitude

### Set Sun Latitude

Positions the sun at a given latitude in the sky.

**Contents**
+ Inputs
+ Outputs

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node |
| Latitude | Number | Sun latitude value to specify. |
| Force Update | Boolean | Forces an immediate update of the entire sky. Use this parameter to make sudden changes to the sun position. For more information, see Environment Nodes. |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Set Sun Longitude

### Set Sun Longitude

Positions the sun at a given longitude in the sky.

**Contents**
+ Inputs
+ Outputs

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Longitude | Number | Sun longitude value to specify. |
| Force Update | Boolean | Forces an immediate update of the entire sky. Use this input to make sudden changes to the sun position. For more information, see Environment Nodes. |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node finishes. |

## Enabling a Firewall

### Enabling a Firewall

To harden your setup, turn on firewall rules on every machine that runs the Asset Processor or Lumberyard Editor, configuring them so that they:
+ Block inbound traffic from untrusted IP addresses on ports 4600, 9432, 9433, and 45643.
+ Reject connections originating from any address other than 127.0.0.1.
+ When several machines collaborate (for instance, a PC paired with a Mac), permit traffic on ports 4600, 9432, 9433, and 45643 only from those machines' IP addresses while denying everything else.

Consult your operating system's documentation for the steps to administer firewall settings.

## Setting up Amazon Lumberyard

### Setting up Amazon Lumberyard

Installing Amazon Lumberyard happens in two stages:

1. The installer application handles downloading, extracting, and placing Lumberyard on your system.

1. Setup Assistant then configures and installs further software tailored to how you plan to develop. Choose an **Express Install** to get straight into Lumberyard Editor, or pick a **Custom Install** to tune Lumberyard's capabilities to your workflow.
**Note**
If you intend to create and build new projects, or to add gems to projects you already have, pick **Custom Install** or relaunch Setup Assistant later so this capability is turned on.

Once the installation finishes, open Project Configurator to pick an existing project or start a fresh one. The sections that follow lay out Lumberyard's baseline requirements and walk you through each installation step.

![[Flow chart of the Amazon Lumberyard installation process.]]

**Topics**
+ [System requirements](setting-up-system-requirements.md)
+ [Installing Lumberyard](setting-up-downloading-lumberyard.md)
+ [Upgrading Lumberyard](lumberyard-upgrading.md)
+ [Using Lumberyard Setup Assistant to Set Up Your Development Environment](lumberyard-launcher-intro.md)
+ [Enabling a Firewall](setting-up-firewall.md)
+ [Using the Perforce Plugin with Lumberyard](setting-up-lumberyard-perforce-plugin.md)
+ [Uninstalling Amazon Lumberyard](uninstalling-amazon-lumberyard.md)

## Using the Perforce Plugin with Lumberyard

### Using the Perforce Plugin with Lumberyard

For source control, Lumberyard works together with Perforce. Settings are applied through the `p4 set` command, while the Perforce visual client (P4V) handles selectively syncing and submitting changed assets.

Configure the way Lumberyard talks to Perforce through the **Perforce Settings** dialog box. When that dialog box opens, it caches and fills in these settings:
+ **Server** (`P4PORT`)
+ **User** (`P4USER`)
+ **Workspace** (`P4CLIENT`)
+ **Charset** (`P4CHARSET`)
**Note**
`P4_<P4PORT>_CHARSET` gets cached as well. When that value lines up with your current `P4PORT`, it is the one applied; if not, the `P4CHARSET` value takes over. As an illustration, with `P4PORT` set to **my.perforce.server.com:1666**, the engine would apply the value **P4_my.perforce.server.com:1666**.

When a method that supersedes the `p4 set` command supplies your Perforce connection settings, some values can become read-only. These are the connection methods that may take away your ability to edit a setting:
+ Config – This connection setting is governed by a configuration file. When one is found, its path is shown. When none is found, you can inspect the `P4CONFIG` setting.
+ Environment – This connection setting is governed by your system environment. To clear such overrides, look in your system's control panel.

**To use the Perforce plugin menu**

1. In Lumberyard Editor, click the P4 icon in the bottom toolbar.
**Note**
The connection status appears when you hover over the icon.

1. From the drop-down menu, you have these choices:
   + Toggle the plugin by clicking **Enable** or **Disable**. Choosing **Enable** lets you operate online, while choosing **Disable** keeps you working offline.
**Note**
No changes are recorded while offline. Working offline means you have to reconcile your work by hand once you reconnect to Perforce.
   + Click **Settings** to inspect or change your Perforce settings.

Click **Reset** on any value to bring back its default. Once done, click **OK** so your changes take effect.

## Set Wind Direction

### Set Wind Direction

Sets the global wind's direction. How far the **Wind Direction** vector extends tells you the wind's strength.

**Contents**
+ [Inputs](#set-wind-direction-node-input)
+ [Outputs](#set-wind-direction-node-output)

![[setwinddirectionnode, setwinddirection]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Wind Direction | Vector3 | Wind direction to specify. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Adding Sun Rays

### Adding Sun Rays

You can produce a sun rays effect that mimics the light shafts the sun throws off under particular atmospheric conditions.

**To add sun rays**

1. From Lumberyard Editor, open **Tools**, **Other**, **Time Of Day**.

1. Within the **Parameters** pane, under **Sun Rays Effect**, tune the [Sun Ray Effects Parameters](sky-tod-parameters.md#sun-ray-effects-time-of-day-parameters) however you need.

1. Close the **Time of Day** editor.

## Adding Cascaded Sun Shadows

### Adding Cascaded Sun Shadows

You can build several cascaded shadow maps for a level to manage how sun shadows appear at different distances. A higher cascade sits farther from the camera (cascade 0 being nearest) and carries lower shadow resolution.

**To create cascaded sun shadows**

1. From Lumberyard Editor, open **Tools**, **Other**, **Time Of Day**.

1. Within the **Parameters** pane, under **Shadows**, tune the [Shadows Parameters](sky-tod-parameters.md#shadows-time-of-day-parameters) for each shadow cascade however you need.

1. Close the **Time of Day** editor.

## Setting Nighttime Atmospheric Effects

### Setting Nighttime Atmospheric Effects

For dynamic nighttime atmosphere, you configure assorted horizon, moon, and star-field parameters.

**To set nighttime atmospheric parameters**

1. From Lumberyard Editor, open **Tools**, **Other**, **Time Of Day**.

1. Within the **Parameters** pane, under **Night Sky** and **Night Sky Multiplier**, tune the [Night Sky Parameters](sky-tod-parameters.md#night-sky-time-of-day-parameters) and [Night Sky Multiplier Parameters](sky-tod-parameters.md#night-sky-multiplier-time-of-day-parameters) however you need.

1. Close the **Time of Day** editor.

## Setting Moon Parameters

### Setting Moon Parameters

You get to specify how the moon shows up in the nighttime sky.

**To set moon parameters**

1. From Lumberyard Editor, open **Tools**, ****Terrain Tool****.

1. Choose **Environment**.

1. Beneath **Moon**, tune the parameters below however you need:
   + **Latitude** – Sets the moon's latitude.
   + **Longitude** – Sets the moon's longitude.
   + **Size** – Tunes the moon's size.
   + **Texture** – Names the asset used to build the moon texture.

## Changing Skybox Parameters

### Changing Skybox Parameters

Follow these steps to adjust the dynamic sky parameters in your level.

**To change dynamic sky parameters**

1. From Lumberyard Editor, open **Tools**, **Other**, **Time of Day**.

1. Within the **Parameters** pane, make your changes to the [Advanced Parameters](sky-tod-parameters.md#advanced-time-of-day-parameters).

1. Close the **Time of Day** editor.

## Setting a Day\-Night Cycle

### Setting a Day-Night Cycle

The Time of Day Editor lets you schedule how environment parameters change over time so they imitate a day-night lighting cycle. It works off a 24-hour timeline graph plus a recording function that saves the shifting environment parameter values into an XML file.

Whatever environment parameter values you alter in the **Parameters** panel of the **Time of Day Editor** apply to the time currently selected.

The Time of Day graph plots how the selected parameter changes over time. Changing a parameter value updates the graph curve at the currently selected time. You can also reshape the curve directly by dragging it up or down between the keyframe points. Yellow dots mark the keyframe points. Add new keyframe points by double-clicking the curve; delete existing ones by double-clicking the keyframes (the yellow dots) themselves. For times falling between keyframe points, Lumberyard interpolates the parameter values.

**Example**
Below is a sample graph from the **Time of Day Editor**.

![[Use the Time of Day Editor to manage a day and night cycle for your game in Lumberyard.]]

**To configure a day-night cycle**

1. From Lumberyard Editor, open **Tools**, **Other**, **Time Of Day**.

1. Within the **Parameters** pane, set the parameter value for each cycle you intend to build, then do the following:

1. Click the red button to begin recording.

1. In the **Time of Day Tasks** pane, beneath **Time**, set **Current Time** to apply the parameter value. The graph then shows the new value at that time.

1. Define another parameter-value-and-current-time pair. Repeat as often as needed to get a believable change over time for the parameter.

1. Click the red button to halt recording.

1. In the **Time of Day Tasks** pane, carry out the tasks below as needed to export, import, and play a time-of-day (day–night) cycle.
****
[[See the AWS documentation website for more details]]

1. Close the **Time of Day** editor.

## Creating Time of Day Sky Effects

### Creating Time of Day Sky Effects

Time of day effects let you build dynamic skies that mimic the shifting lighting as the sun travels across the sky. You can also set up and save a full day–night cycle of changing environment parameters to lend your level extra realism.

The **Time of Day** editor and **Sun Trajectory Tool** are your means of achieving these effects.

**Note**
Every property and parameter in the topics below is disregarded when a static sky (SkyBox) is in use.

**Topics**
+ [Setting Dawn and Dusk Effects](sky-tod-params.md)
+ [Setting a Day-Night Cycle](sky-tod-day-night-cycle.md)

## Setting Dawn and Dusk Effects

### Setting Dawn and Dusk Effects

You can recreate the shifting lighting produced as the sun crosses a dynamic sky. The settings you control include sunrise time, the length of dawn, sunset time, the length of dusk, the current time, and the sun's path.

**To set dawn and dusk effects**

1. From Lumberyard Editor, open **Tools**, **Other**, **Sun Trajectory Tool**.

1. In the **Sun Trajectory Tool**, set the properties and parameter values below however you need.
****
[[See the AWS documentation website for more details]]

1. Close the **Sun Trajectory Tool** editor.

## Console Variable Tutorial

### Console Variable Tutorial

This tutorial walks you through editing existing console variables (CVARs) and making new ones. CVARs let you steer many configurable behaviors in Lumberyard, and you can put them to work in your own game too.

**Note**
This short tutorial targets programmers, and most of it is code.

### Creating CVars

**To create a console variable**

1. In your code editor, open `Code\GameSDK\GameDll\GameCVars.h`, the file that declares every game-specific CVar.

1. Find the `SCVars` struct and declare a new variable inside it, as shown below.

```
   struct SCVars
   {
   	int g_tutorialVar; //add this line

//... pre-existing code ...
   };
   ```

That variable you added holds the variable's current value. To hold fractional numbers, add a variable of type `float` instead.

Next you'll register the CVar with the game engine so the console can change its value.

1. In that same `Code\GameSDK\GameDll\GameCVars.cpp` file, find the `InitCVars` function.

```
   void SCVars::InitCVars(IConsole *pConsole)
   {
   	m_releaseConstants.Init( pConsole );

REGISTER_CVAR(g_tutorialVar, 42, VF_NULL, "This CVar was added using the tutorial on CVars"); //add this line

//... pre-existing code ...
   }
   ```

1. Give the variable a default value and help text. Initialize it with any value valid for the type it was declared with in the header. In the example above, `42` is the default and there's some help text shown to users.

1. When your game unloads, remember to un-register the variable. In `Code\GameSDK\GameDll\GameCVars.cpp`, find and use the `ReleaseCVars` function, as the next example shows.

```
   void SCVars::ReleaseCVars()
   {
   	IConsole* pConsole = gEnv->pConsole;

pConsole->UnregisterVariable("g_tutorialVar", true); //add this line

//... pre-existing code ...
   }
   ```

1. Once your edits are in, remember to compile your code.

### Using the CVar

Now you can change the value of the CVar you made through code, the console, and `.cfg` files.

**From code**
To reach the variable's value in your game code, go through the `g_pGameCVars` pointer, as shown next.

```
int myTutorialVar = g_pGameCVars->g_tutorialVar;
```

**From the console**
To set the cvar's value from the console, use `cvar_name=cvar_value`. The example below sets the `g_tutorialVar` console variable to 1337.

```
g_tutorialVar = 1337
```

**From .cfg files**
You can also override a CVar's default value from one of the `.cfg` files. Each time a CVar is given a value, the prior one is thrown away, so the final assignment wins.

The list below gives the initialization order for console variables.

1. The value set in `GameCVars.cpp` where `REGISTER_CVAR` appears. (Changing it here means recompiling.)

1. The value set in the `system.cfg` file.

1. The value set in the user's `user.cfg` file.

1. Any value assigned while the game runs.

**Tip**
To change an existing CVar's default without compiling, add a line to `system.cfg` that overrides the default.

## Working with Amazon Lumberyard systems APIs

### Working with Amazon Lumberyard systems APIs

Amazon Lumberyard ships a range of APIs for reaching and driving key parts of the Lumberyard engine from your game, among them a new in-game console and a new event management system.

You call these C++ APIs from your own code, and they supply core infrastructure for your game — messaging and communications plus an in-game console that supports variables and functors.

You'll find these APIs declared in the headers below:
+ Event.h (in %`INSTALL_ROOT`%\dev\Code\Framework\AzCore\AzCore\EBus\) for [AZ::Event](az-event.md)
+ IConsole.h (in %`INSTALL_ROOT`%\dev\Code\Framework\AzCore\AzCore\IConsole\) for [AZ::Console](az-console.md)
+ Interface.h (in %`INSTALL_ROOT`%\dev\Code\Framework\AzCore\AzCore\Interface\) for [AZ::Interface](az-interface.md)

Some of these systems APIs supersede functionality from earlier versions or offer alternatives — for instance AZ::Console in place of CryConsole, and AZ::Event in place of EBus.

For the C++ API reference docs, see the [Amazon Lumberyard C++ API Reference].

**Topics**
+ [AZ::Console](az-console.md)
+ [AZ::Event<...>](az-event.md)
+ [AZ::Interface<T>](az-interface.md)

## Copying and Moving Terrain Areas

### Copying and Moving Terrain Areas

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

You can duplicate and relocate regions or patches of terrain — vegetation, water, and other level objects included. Rotating terrain sections is possible too.

**To copy or move a section of terrain**

1. In **Rollup Bar**, on the **Terrain** tab, click **Move Area**.

1. Click **Select Source**, then click within the level to mark out the volume to copy or move.

1. Click **Select Target**, then click within the level to mark out where the target volume goes.

1. Tune the parameters below however you need.
**Sync Height**
Matches the Z position of the source and target volumes.
**Target Rotation**
Spins the source volume counterclockwise by the chosen amount as it moves to the target spot.
**DymX, Y, Z**
Resizes the source volume's dimensions.
**Only Vegetation**
Moves or copies only the vegetation and other objects, leaving the terrain itself untouched.
**Only Terrain**
Moves or copies only the terrain, leaving vegetation and other objects untouched.

1. Click **Copy** or **Move**.

## Setting Heightmap Properties

### Setting Heightmap Properties

The Terrain Editor lets you set a range of heightmap properties and parameters that shape the terrain profile.

**To set heightmap properties**

1. From Lumberyard Editor, click **Game**, **Terrain**, **Edit Terrain**.

1. In **Terrain Editor**, click **Modify**, then click and adjust the various properties and parameters below:
**Make Isle**
Drops the heightmap down so ocean surrounds it.
**Remove Ocean**
Pushes the ocean level to –100000 meters.
**Set Ocean Height**
Sets the ocean level in meters.
**Set Terrain Max Height**
Sets the height ceiling for the tallest mountain. (Defaults to 1024 meters.)
**Set Unit Size**
Sets the heightmap's meters-per-texel size.
**Flatten**
Levels terrain toward a higher or lower point.
**Smooth**
Strips every hard edge out of the heightmap.
**Smooth Slope**
Strips hard edges out of the heightmap's steep areas.
**Smooth Beaches/Coast**
Strips hard edges out of the heightmap's flat areas.
**Normalize**
Makes sure the full greyscale range gets used between the **Max Height** value and zero.
**Reduce Range (Light)**
Shrinks the heightmap's mountains.
**Reduce Range (Heavy)**
Shrinks the heightmap's mountains.
**Erase Terrain**
Wipes all heightmap data.
**Resize Terrain**
Resizes the terrain heightmap.
**Invert Terrain**
Flips all grayscale data, swapping black for white and vice versa.

## Creating a Terrain Heightmap

### Creating a Terrain Heightmap

When building a heightmap in Lumberyard Editor, you start by setting the resolution and grid spacing, which together fix the terrain size. Terrain size comes from multiplying heightmap resolution by meters per texel, and it shouldn't go beyond 4096 x 4096 kilometers.

Meters per texel is the on-grid distance in meters between two neighboring vertices. So a value of two puts a grid point every two meters. Bigger values yield larger terrain, but at the same heightmap resolution it carries less detail.

The images below show a terrain heightmap next to the terrain it produces.

**Example Terrain Heightmap**

![[Create a terrain heightmap in Lumberyard]]

**Example Generated Terrain**

![[]]

For the best-quality terrain heightmap in a 2K world, use these settings:
+ 2K heightmap
+ 2K splatmaps

Because the splat weighting is computed and stored in the terrain mesh, keep the splatmaps at the same resolution as the terrain heightmap.
+ 4K – 16K megaterrain color map

**To create a heightmap using the Terrain Editor**

1. From Lumberyard Editor, click **File**, **New.**

1. In **New Level**, type a file name and directory location for the heightmap file.

1. Pick the **Heightmap Resolution** and **Meters per Texel** values you want, then click **OK**.

1. In the editor menu, click **Game**, **Terrain**, **Edit Terrain**.

1. In Terrain Editor, click **Tools**, **Generate Terrain**.

1. In **Generation**, tune the parameter values below however you need.
**Feature Size**
Governs how much land is generated.
**Bumpiness/Noise (Fade)**
Governs how bumpy or deformed the surface gets.
**Slope Detail (Passes)**
Governs how many times the effect is applied.
**Seed (Random Base)**
Governs how much random variation the heightmap carries.
**Slope Smoothing (Blur Passes)**
Sets how many times smoothing runs over the noise filter.
**Cover (Exp. Substract)**

**Sharpness (Exp. Base)**
Governs how sharp the surface is.
**Sharpness (Freq. Step)**
Governs how many times the sharpness filter runs over the surface.

## Exporting a Terrain Heightmap

### Exporting a Terrain Heightmap

A heightmap file made in the Terrain Editor can be exported to any of these formats:
+ `.asc` (32-bit)
+ `.bt` (32-bit)
+ `.tif` (32-bit)
+ `.pgm` (16-bit)
+ `.raw` (16-bit)
+ `.r16` (16-bit)
+ `.bmp` (8-bit)
+ `.png` (8-bit)

**To export a heightmap**

1. From Lumberyard Editor, choose **Game**, **Terrain**, **Edit Terrain**.

1. In **Terrain Editor**, choose **File**, **Export Heightmap**, then type a file name and directory location.

## Importing a Terrain Heightmap

### Importing a Terrain Heightmap

To keep full 32-bit heightmap resolution, import your heightmap file in one of these formats.
+ `.asc`
+ `.bt` (binary terrain) – Highest precision
+ `.tif` (32-bit)

The formats below are supported but discouraged, since they import at 16-bit or 8-bit resolution. We suggest at least 16-bit for heightmaps, because 8-bit can leave terrain looking blocky.
+ `.pgm` (16-bit)
+ `.raw` (16-bit)
+ `.r16` (16-bit)
+ `.png` (8-bit)
+ `.bmp` (8-bit)
+ `.tif` (8-bit or 16-bit)

Lumberyard Editor only imports a single heightmap for the whole terrain. You can, though, import color or texture data into individual terrain tiles. For details on importing color maps, see [Importing a Megaterrain Texture](terrain-import-color-megaterrain.md).

When you try importing a file whose resolution differs from your current heightmap, Lumberyard asks you to pick one of these:
+ Clip the imported file to drop any values sitting outside your existing heightmap's boundary.
+ Resize the imported file, shrinking or stretching it to fit the heightmap. Resizing can introduce artifacts that leave terrain looking blocky.
+

**Note**
When your heightmap resolution exceeds your level's resolution, downsample the heightmap in an external graphics application before importing it into Lumberyard.
If, say, you try importing a 4k heightmap into a 2k level, Lumberyard offers to clip or resize it. That may do, but downsampling in an external graphics application gives better results.

**To import a heightmap**

1. From Lumberyard Editor, choose **Game**, **Terrain**, **Edit Terrain**.

1. In **Terrain Editor**, choose **File**, **Import Heightmap**.

## Using the Terrain Heightmap

### Using the Terrain Heightmap

The heightmap forms the foundation of your level's terrain. There are three ways to get one:
+ Create a new heightmap using the Terrain Editor
+ Create a new heightmap using a third-party terrain-building tool
+ Importing an existing heightmap

**Topics**
+ [Creating a Terrain Heightmap](terrain-heightmap-create.md)
+ [Setting Heightmap Properties](terrain-editor-ref.md)
+ [Importing a Terrain Heightmap](terrain-heightmap-import.md)
+ [Exporting a Terrain Heightmap](terrain-heightmap-export.md)
+ [Resizing a Terrain Heightmap](terrain-heightmap-resize.md)
+ [Rotating a Terrain Heightmap](terrain-heightmap-rotate.md)
