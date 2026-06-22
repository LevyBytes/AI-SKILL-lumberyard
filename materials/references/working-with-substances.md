# Working With Substances, Texture Best Practices, Working With Textures, Texture Map Types ...

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Working with Substances; Texture Best Practices; Working with Textures; Texture Map Types; Using Vertex Colors; Developing for Android and iOS with Lumberyard; NVIDIA Blast gem; Simulated destruction with NVIDIA Blast; Specify destruction properties with Blast materials; On Render Finished.

## Working with Substances

### Working with Substances

Substances are procedural materials authored in Allegorithmic's Substance Designer. Lumberyard can import Substance `.sbsar` files through the Substance Editor.

### Creating Substances for Lumberyard

When you author Substances for Lumberyard in Allegorithmic's Substance Designer, using the **PBR Specular/Glossiness** substance as your starting point is recommended. That route means fewer tweaks to your default substance outputs. You will, however, need to delete the **Glossiness** output and tuck the **Gloss** map into the alpha channel of the **Normal** map output within Substance Designer.

To take a **PBR Metallic/Roughness** Substance and convert it for Lumberyard, work through these steps:
+ Switch the **BaseColor** output node to **Diffuse**.
+ Add a **Specular** output node in the Substance Graph.
+ Add an **RGB-A Merge** node in the Substance Graph.
  + Route the node that originally fed the **Normal** map into the **RGB** input.
  + Keep in mind that this node's **A (Alpha)** input gets connected later.
  + Route this merge node's output into the input of the **Normal** output node.
+ Add a **BaseColor/Metallic/Roughness** converter node in the Substance Graph.
  + Route the node that originally fed the **BaseColor/Diffuse** map into this converter node's **BaseColor** input.
  + Route the node that originally fed the **Roughness** map into this converter node's **Roughness** input.
  + Route the node that originally fed the **Metallic** map into this converter node's **Metallic** input.
  + Route this converter node's **Diffuse** output into the input of the **Diffuse** output node.
  + Route this converter node's **Specular** output into the input of the **Specular** output node.
  + Route this converter node's **Glossiness** output into the **A (Alpha)** input of the **RGB-A Merge** node.
+ Delete the **Roughness** output node.
+ Delete the **Metallic** output node.
+ Save your Substance, then publish the `.sbs` as a `.sbsar` for import into Lumberyard.

### Exporting Substances for Lumberyard

When you use Allegorithmic's Substance Designer to export textures to Lumberyard, be careful to pick the right file type. These file types export correctly: `.tif`, `.tga`, `.bmp`. Steer clear of these common file types when exporting: `.png`, `.jpg`, `.psd`.

**To export textures in Substance Designer for Lumberyard**

1. From the **File** menu, click **Export Textures**.

1. Click the **Configuration** tab, then under **Presets** choose **Amazon Lumberyard**.

1. Click the **Export** tab. In the file type drop-down menu (upper right corner), pick one of these file types:
   + `.tif`
   + `.tga`
   + `.bmp`

1. Click **Export**.

### Working with Substance in Lumberyard

With Substance Editor you can edit Substance material properties and view substances on objects in real time. Substance Editor can also generate and export static textures out of Substances.

![[]]

A few things to bear in mind while working with Substances in Substance Editor:
+ The Substance Gem has to be enabled for the project first using [Creating Lumberyard projects](configurator-intro.md). For more on Gems, see [Add modular features and assets with Gems](gems-system-gems.md).
+ After importing substance files, restart Lumberyard Editor before the substance textures render correctly.
+ Alongside the imported `.sbsar`, in that same directory, Lumberyard writes a `.smtl` (substance material) file plus a `.sub` (substance texture) file — these are what you use to put the substance material or its textures onto objects.
+ Out of the box, an `.smtl` file pulls in the `.sub` files, routing each into the channel that matches its output in the `.sbsar` you published from Substance Designer. A diffuse output texture, for one, lands in that `.smtl` file's diffuse channel.

**To use Substance Editor**

1. Open Lumberyard Editor and choose **Tools**, **Plug-Ins**, **Substance Editor**. Alternatively, click the Substance icon in Lumberyard Editor's main toolbar.

1. To refresh imported `.sbsar` files, click **Edit**, **Reimport Substance**. Your current changes stay intact.

1. To delete a substance, click **File**, `Delete Substance`.
**Note**
This permanently strips the substance and every associated asset out of the `.sbsar` project, and the Windows Recycle Bin can't recover them.

### Console Variables for Substances

To govern how the CPU and memory handle Substances, set the CVars below in your `system_windows_pc.cfg` file or `editor.cfg` file.

**`substance_engineLibrary`**
Moves substance work off the CPU and onto the GPU, which opens the door to higher-resolution texture output. Picks which engine the substance plugin loads. Possible values are PC: [`sse2`|`d3d10`|`d3d11`]. By default it's `sse2`, meaning the CPU.

**`substance_commitRenderOptions`**
Commits CPU and memory changes on the spot rather than deferring them to the following render call.

**`substance_coreCount`**
Dictates the number of CPU cores devoted to Substance rendering. Set it to `32` to grab every core. The setting carries weight only with CPU-based engines.

**`substance_memoryBudget`**
Sets, in megabytes, how much memory Substance rendering uses. The default is 512.

## Texture Best Practices

### Texture Best Practices

As you create textures, weigh these best practices and guidelines:
+ Get the job done with as few textures as possible.
+ Keep road textures horizontal.
+ Lean on detail maps to bring detail and crispness to lower-resolution textures. Use them to lay extra grain over wood, more cracks across a concrete wall, or thin scratches onto car paint.
+ Where you can, reuse normal maps and specular maps to conserve texture memory; normal maps cost twice as much memory as regular textures. For example, with several kinds of floor tiles, brick walls, and concrete walls, author the textures so they can share one normal map and specular map.
+ Pack textures for small generic items like pipes and railings together to cut drawcalls. A house, for example, can use a wall texture, a roof texture, and a detail sheet holding all the windows, frames, and doors — saving on materials and drawcalls.
+ Don't size a texture beyond how big it ever shows up onscreen. Take a roof on a tall building that the player and camera never get near: its texture should be smaller than, say, a ground texture.
+ Use decals to break up tiled textures and make up for limited texture amounts. Dirt and stain decals are a quick way to break up tiling.
+ Use vertex colors to introduce variety, depth, and color shifts. Vertex painting together with pre-baked vertex lighting is a low-cost route to giving objects more depth and visual interest.
+ Use grayscale textures that you can color-tint to save texture memory. Cars, fences, barrels, and crates are objects that gain from this technique.

## Working with Textures

### Working with Textures

Textures let you add color, depth, and detail to a surface. A repeating brick-and-mortar texture, for instance, can stand in for a brick wall instead of building geometry for every single brick.

A texture is an image file made up of pixels, called texels, each one sitting at a coordinate fixed by the texture's width and height. Those coordinates then map to values from 0 to 1 along a U (width) and V (height) axis. The result is a 2D texture map saved in a `.DDS` file.

Mapping a texture map's UV coordinates to the matching UV coordinates at the vertices of a 3D object is, in turn, called UV mapping. In effect, this wraps the 2D texture around the 3D object.

Which textures appear, and how they're applied, is decided by the shader chosen for a material. A material's shader can apply more than one texture.

Textures used in Lumberyard are typically made in Adobe Photoshop or another DCC tool.

**Topics**
+ [Texture Map Types](mat-texture-types.md)
+ [Texture Settings Editor](texture-settings-editor.md)
+ [Texture Best Practices](mat-texture-best-practices.md)
+ [Working with Diffuse Maps](mat-maps-diffuse.md)
+ [Working with Normal Maps](mat-maps-normal-intro.md)
+ [Working with Gloss Maps](mat-maps-gloss.md)
+ [Working with Detail Maps](mat-maps-detail-intro.md)
+ [Working with Decals](mat-maps-decal-intro.md)
+ [Displacement Maps and Tessellation](mat-maps-displacement-intro.md)

## Texture Map Types

### Texture Map Types

The Resource Compiler (RC) converts and compiles source texture files into `.DDS` format. When you don't set presets for the source file, the Resource Compiler does the following:
+ Files carrying a _ddn or _bump suffix produce an uncompressed RGBA or U8V8 NormalMap `.DDS` file with height data in the alpha channel.
+ Files with a non-white (below 255) alpha channel produce a DXT3-compressed `.DDS` file.
+ Files lacking an alpha channel produce a DXT1-compressed `.DDS` file.

**Texture Map Types**

| Texture Map | Filename Suffix | Description |
| --- | --- | --- |
| Diffuse map | _diff | Sets an object's main color. |
| Normal map | _ddn | Sets the direction of normals across an object's surface. The RGB normal map records the normal direction for every pixel in the texture. |
| Normal with Gloss map | _ddna | Delivers physically-correct results. DDNA textures are ordinary DDN textures with the gloss map tucked into the Alpha channel. |
| Environment map | N/A | Gives an object a reflective look; this map keeps the picture that bounces off it. |
| Displacement map | _displ | Lends an object more depth and definition when used with tessellations, parallax occlusion mapping (POM), and offset bump mapping (OBM). |
| Detail map | _detail | Brings extra detail to a surface. This texture map acts like a second material layer and isn't affected by the object's mapping. |
| Emittance Multiplier | N/A | Scales the emissive color. |
| Blend (layer) | N/A | Blends several textures with an adjustable mask texture and a vertex alpha. |

## Using Vertex Colors

### Using Vertex Colors

Vertex color, or vcolor, is just a color holding RGB and alpha channel values for each vertex of a mesh. You can put vertex color and alpha to work for multi-texturing, transparency, or fake ambient occlusion.

Most commonly, vertex color is multiplied against the Diffuse color, tinting or darkening the color map.

For non-color uses, the usual approach treats every color channel as an independent monochrome value set, which lets a single vertex color steer, for instance, three separate per-vertex effects.

You enable the Vertex Colors Shader Generation parameter through the Material Editor, a component of Lumberyard Editor.

For a solid example of vertex colors in action, see [Defining Vegetation Vertex Colors with a DCC Tool](vegetation-bending-detail-intro.md#vegetation-bending-detail-vertex-colors).

## Developing for Android and iOS with Lumberyard

### Developing for Android and iOS with Lumberyard

Out of the box, Amazon Lumberyard supports building your game and shipping it to Android and iOS devices. This part of the guide covers getting your projects running on mobile, the design considerations that matter on these platforms, and the workflows unique to them. You'll also see how the Virtual File System (VFS) server streams assets on demand to your game running on a real device, and how to get going with Device Farm for testing your mobile project at scale.

Dig into the Android and iOS documentation first to learn the requirements and configuration needed to get started on each platform. After that's running, work through the remaining topics in this section to wrap up the generic setup and take your Lumberyard project further toward a strong mobile experience.

**Topics**
+ [Lumberyard Android support](android-intro.md)
+ [iOS Support](ios-intro.md)
+ [Design Considerations for Creating Mobile Games Using Lumberyard](ios-android-design-considerations.md)
+ [Lumberyard Performance Tuning Guidelines for Mobile Devices](ios-android-performance-guidelines.md)
+ [Modifying Project Settings for Mobile Device Games](mobile-project-settings-tool.md)
+ [Updating Graphics Settings for Android and iOS](ios-android-updating-graphics-settings.md)
+ [Adding IP Addresses to Allow Access to the Asset Processor and Remote Console](ios-android-adding-ip-addresses.md)
+ [Running the Shader Compiler on Amazon EC2](ios-android-running-shader-compiler-amazon-EC2.md)
+ [Using AWS Device Farm in Lumberyard Editor](ios-android-deployment-tool-device-farm-integration.md)

## NVIDIA Blast gem

### NVIDIA Blast gem

****

| --- |
| This feature is an [experimental] release and is subject to change.  |

Drawing on the NVIDIA Blast library, the **NVIDIA Blast** gem brings fast, high-fidelity destruction simulation to Amazon Lumberyard.

**Note**
Creating assets with NVIDIA Blast for Lumberyard calls for a SideFX Houdini commercial or indie license; an apprentice license won't do. See [SideFX's home page] for more about Houdini.
Houdini 18.0 is required by the precompiled Houdini plug-ins that come with the **NVIDIA Blast** gem.

For developer-facing details on NVIDIA Blast, see [Simulated destruction with NVIDIA Blast](nvidia-blast-intro.md).

**Contents**
+ [Functionality provided by the NVIDIA Blast gem](#nvidia-blast-functionality)
+ [Enable the NVIDIA Blast gem](#enable-gem-nvidia-blast)

### Functionality provided by the NVIDIA Blast gem

Here is what the NVIDIA Blast gem delivers:
+ A **Blast Family Mesh Data** component for attaching NVIDIA Blast meshes to an entity.
+ A **Blast Family** component that switches on NVIDIA Blast simulation for an entity.
+ A **Blast Configuration** editor reachable from the **Tools** menu in Lumberyard Editor.
+ **Blast Materials** for setting physical properties on NVIDIA Blast assets, reachable in **Asset Editor**.
+ **Blast Script Canvas** nodes for scripting destruction simulation.
+ Plug-ins plus Houdini Digital Assets for SideFX Houdini that fracture geometry and export NVIDIA Blast assets.
+ A Python Asset Builder that processes NVIDIA Blast assets and produces blast slices.
+ A public C++ API through which other systems and gems can tap NVIDIA Blast simulation functionality.

### Enable the NVIDIA Blast gem

Turning on the NVIDIA Blast gem goes like this:

1. With [Project Configurator](configurator-projects.md), add the **NVIDIA Blast** gem to your project. As dependencies, the **NVIDIA Blast** gem needs these gems:
   + **LmbrCentral**
   + **PhysX**
**Important**
It isn't mandatory, but we strongly suggest enabling the [Python Asset Builder gem](python-asset-builder.md) alongside the **NVIDIA Blast** gem. A Python asset builder script bundled with the **NVIDIA Blast** gem automatically processes mesh assets for NVIDIA Blast and produces a blast slice asset.

1. Configure your project. Use the following command.

```
   lmbr_waf configure
   ```

1. Build your project. Use the following command.

```
   lmbr_waf build_win_x64_vs2019_profile -p all --progress
   ```

For more on gems, see the [Gems system documentation](gems-system-gems.md).

## Simulated destruction with NVIDIA Blast

### Simulated destruction with NVIDIA Blast

****

| --- |
| This feature is an [experimental] release and is subject to change.  |

Using **NVIDIA Blast** in Amazon Lumberyard, you simulate destruction by authoring blast assets in SideFX Houdini and building entities that carry the **Blast Family** and **Blast Family Mesh Data** components.

Before you can use **NVIDIA Blast**, the [NVIDIA Blast gem](nvidia-blast.md) has to be enabled.

**Note**
Creating assets with NVIDIA Blast for Lumberyard calls for a SideFX Houdini commercial or indie license; an apprentice license won't do. See [SideFX's home page] for more about Houdini.
Houdini 18.0 is required by the precompiled Houdini plug-ins that come with the **NVIDIA Blast** gem.

### NVIDIA Blast features

Here are the features NVIDIA Blast brings:
+ Fracture geometry and author blast assets in SideFX Houdini using the bundled Houdini plug-ins and Houdini Digital Assets (HDAs).
+ Build several levels of destruction for simulation.
+ Process and stand up assets quickly and automatically with the bundled Python Asset Builder for NVIDIA Blast.
+ Author blast materials that define how much force it takes to set off destruction simulation on blast assets.
+ Attach NVIDIA Blast assets to entities via the **Blast Family** and **Blast Family Mesh Data** components.
+ Script destruction using the bundled **Script Canvas** nodes for NVIDIA Blast.
+ Debug NVIDIA Blast simulations through real-time debug visualizations.

### Using NVIDIA Blast

For in-depth information on NVIDIA Blast, consult the topics below.

[Blast Family component](component-blast-family.md) - Blast Family component reference.

[Blast Family Mesh Data component](component-blast-family-mesh-data.md) - Blast Family Mesh Data component reference.

[Install NVIDIA Blast plug-ins](nvidia-blast-install-houdini-plugin.md#nvidia-blast-plugin-install) - Install the NVIDIA Blast plug-ins and Houdini Digital Assets.

[Create assets for NVIDIA Blast](nvidia-blast-create-blast-asset.md) - Fracture meshes in Houdini and export assets for NVIDIA Blast.

[Processing assets for NVIDIA Blast](nvidia-blast-process-blast-asset.md) - Process NVIDIA Blast assets for Lumberyard.

[Simulate destruction with NVIDIA Blast](nvidia-blast-simulate.md) - Create entities with NVIDIA Blast assets and simulate destruction.

[Partial destruction with NVIDIA Blast](nvidia-blast-static-chunks.md) - Use attributes to create partial destruction.

[Specify destruction properties with Blast materials](nvidia-blast-materials.md) - Use a blast material to define the force required to trigger destruction.

[NVIDIA Blast visual debugger](nvidia-blast-debug.md) - Use the visual debugger for NVIDIA Blast.

[Script Canvas nodes for NVIDIA Blast](nvidia-blast-script-canvas.md) - Script destruction simulation in Script Canvas.

### NVIDIA Blast references

[NVIDIA Blast documentation] at the NVIDIA GAMEWORKS developer portal.

## Specify destruction properties with Blast materials

### Specify destruction properties with Blast materials

****

| --- |
| This feature is an [experimental] release and is subject to change.  |

Bonds are what hold the chunks of a blast asset together. A blast material spells out which kinds of forces can harm those bonds, the least amount of force capable of harming them, and how much damage a bond can take before it gives way.

**Important**
When it comes to making believable destructible entities, blast materials are essential. Even passive forces such as gravity can build up damage on a blast asset over time, setting off destruction when no obvious outside force or collider has touched the asset.
Big destructible assets like buildings have large chunks that need stronger bonds and higher damage thresholds to keep destruction from triggering early.

**Contents**
+ [Create Blast materials](#nvidia-blast-create-blast-material)
+ [NVIDIA Blast configuration](#nvidia-blast-configuration)
+ [Blast material properties](#nvidia-blast-material-properties)

### Create Blast materials

A blast material library is where blast materials are kept. You set the project's blast material library in the **Blast Configuration** editor. To assign a blast material, use the **Blast Family** component of the entity.

**To create a blast material**

1. Off the **Tools** menu, pick **Asset Editor**.

1. Within **Asset Editor**, pick **New** from the **File** menu, then choose **Blast Material**. A new **Blast Material** shows up in **Asset Editor**.

1. Set the **Material name** property. You'll later reference this identifier to attach the material to a given **Blast Family** component.

1. Configure the blast material's properties. For details, consult [Blast material properties](#nvidia-blast-material-properties) below.

1. Make more Blast materials by picking the **+** button at the top right of the Blast material list.

1. Save the Blast material library. Within **Asset Editor**, pick **Save as** from the **File** menu.

1. In the **Save as...** window, browse to a suitable directory in your project, name the blast material library, then pick **Save**.

### NVIDIA Blast configuration

You set the project's blast material library inside **Blast Configuration**.

**To use Blast Configuration**

1. Off the **Tools** menu, pick **Blast Configuration**.

1. Set the **Blast material library** for your project. Pick the **Folder** button beside **Blast material library** and choose the blast material library you made.

1. Set the **Stress solver iterations** property. Impact forces are what generate stress damage. This property fixes how many iterations the stress solver runs per tick for each **Blast Family** component. Allowed values run from **0** to **50000**.

From here on you can assign blast materials out of the blast material library to **Blast Family** components.

### Blast material properties

Blast materials run on the ideas of *health* and *damage*. Bonds hold chunks together. Every bond carries a certain amount of health. *Impulse forces* acting on the chunks are what deal damage to the bonds. Impulse forces produce damage two ways:
+ **Vector damage** results when impulse forces — a shock wave, wind, or gravity, for instance — act on the Blast entity.
+ **Stress damage** results from the impulse forces of impacts, like a projectile that strikes the Blast entity.

**Material name**
The material's name. Use this identifier to pick the material from the library for **Blast Family** components.

**Health**
By default each bond has a health of **1.0**. The **Health** property multiplies that default bond health to set the health for every bond in the Blast asset.
Vector damage gets subtracted from **Health**. The bond is destroyed once **Health** drops to **0.0**.
For stress damage, **Health** acts as a threshold. No damage applies unless a given tick pushes past that threshold.

**Force Divider**
Force Divider is a *hardness* divisor that holds the scale of impulse forces within a sensible range so stress damage stays limited.
Vector damage arrives as a scalar and **Force Divider** has no effect on it.
Stress damage calculations account for how many bonds are connected, which makes the asset considerably tougher to destroy. The formula for stress damage is `StressDamage=ImpulseForce/(ForceDivider*ConnectedBonds)`.

**Minimum damage threshold**
The lower limit for vector damage. A vector damage value under the minimum threshold is ignored. A vector damage value above the minimum threshold is then weighed against the **Maximum damage threshold**.

**Maximum damage threshold**
The upper limit for vector damage. A vector damage value under the maximum threshold is subtracted from **Health**. A vector damage value above the maximum threshold means only the **Maximum damage threshold** value is subtracted from **Health**.

**Stress linear factor**
During stress-damage computation, this scales the linear forces. Its default is **1.0**.

**Stress angular factor**
During stress-damage computation, this scales the angular forces. Its default is **1.0**.

## On Render Finished

### On Render Finished

Once a procedural material's update has finished rendering, this node fires.

It lets you catch the moment when texture updates queued by the **[Render Asynchronous](render-asynchronous-node.md)** node have completed.

**Contents**
+ [Outputs](#on-render-finished-node-output)

![[OnRenderFinished triggers when the procedural material render finishes.]]

To confirm the finished render is the one you care about, match up the **Render ID** values returned by the **[Render Asynchronous](render-asynchronous-node.md)** and **On Render Finished** nodes. The **Equal To (==)** node handles this, as the example below shows.

![[Verify the Render ID for the Render Asynchronous and On Render Finished nodes.]]

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when a procedural material render update is complete. |
| Render ID | Number | Unique ID for the scheduled render process. |
