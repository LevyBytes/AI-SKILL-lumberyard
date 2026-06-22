# Resizing A Terrain Heightmap, Rotating A Terrain Heightmap, Creating High Quality Terrain, Importing And Exporting Terrain Blocks ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Resizing a Terrain Heightmap; Rotating a Terrain Heightmap; Creating High Quality Terrain; Importing and Exporting Terrain Blocks; Importing and Exporting Terrain Data; Creating Terrain; Terrain Brush Parameters; Using the Flatten Brush; Using the Holes Brush; Creating Landforms and Topography; Using the Rise/Lower Brush; Using the Smooth Brush; Preparing the River Terrain; Adjusting River Spline Geometry; Splitting and Merging Rivers; Adjusting Road Spline Geometry; Splitting and Merging Roads; Importing Splat Maps.

## Resizing a Terrain Heightmap

### Resizing a Terrain Heightmap

Resizing the terrain heightmap means altering your heightmap's resolution. Terrain size comes from multiplying heightmap by meters per texel, and during a resize this product shouldn't go beyond 4096x4096 meters.

Meters per texel is the on-grid distance in meters between two neighboring vertices. So a value of two puts a grid point every two meters. Bigger values yield larger terrain, but at the same heightmap resolution it carries less detail.

**To resize a heightmap**

1. From Lumberyard Editor, click **Game**, **Terrain**, **Resize Terrain**.

1. For **Heightmap Resolution**, pick the value you want.

1. For **Meters Per Texel**, pick the value you want.

## Rotating a Terrain Heightmap

### Rotating a Terrain Heightmap

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

Reorienting a heightmap takes only a short sequence of actions.

**To rotate the heightmap**

1. On the **Terrain** tab of the **Rollup Bar**, choose **Move Area**.

1. Choose **Select Source**.

1. Down at the bottom of Lumberyard Editor, type the heightmap center's **X** and **Y** coordinates, then choose **Lock Selection**.

1. Choose **Select Target** and run through Step 3 again.

1. Pick a degree value under **Target Rotation**.

## Creating High Quality Terrain

### Creating High Quality Terrain

Once a level exists, you can push your terrain's detail up to 2k height alongside 16k color.

**To refine your terrain to a 2k world with 16k color**

1. Within your Lumberyard Editor level, pick **Game**, **Terrain**, **Refine Terrain Texture Tiles**.

1. When the dialog box appears, choose **Yes**, then choose **OK** in the dialog that follows.

1. Save your level.

1. Run steps 1 through 3 again.

1. Pick **Game**, **Terrain**, **Export/Import Megaterrain Texture**.

1. Inside the **Export/Import Megaterrain Texture** tool, click and drag across every tile to select them.

1. Choose **Change tile resolution**, pick **2048x2048**, and then choose **OK**.

The outcome should resemble the figure below. From here, importing and exporting high quality textures is possible.
**Tip**
Confirming that your texture is in 16k color is straightforward. Export it and then open the texture file in a DCC application like Photoshop.

## Importing and Exporting Terrain Blocks

### Importing and Exporting Terrain Blocks

Terrain areas, or blocks, can be brought in and sent out. Whenever you do so, the associated terrain texture layers should travel along with them.

**To import a terrain block and texture layers**

1. From Lumberyard Editor, pick **Game**, **Terrain**, **Import Terrain Block**, and choose a `.trb` file to bring in.

1. Pick **Terrain**, **Terrain Texture Layers**.

1. Pick **File**, **Import Layers** and choose the terrain texture files you want to bring in.

**To export a terrain block and texture layers**

1. From Lumberyard Editor, pick **Game**, **Terrain**, **Export Terrain Block**, and choose a `.trb` file to send out.

1. Pick **Terrain**, **Terrain Texture Layers**.

1. Pick **File**, **Export Layers**, and choose the terrain texture files you want to send out.

## Importing and Exporting Terrain Data

### Importing and Exporting Terrain Data

Terrain data — including color maps, terrain blocks, and splat maps — can be imported and exported.

**Topics**
+ [Importing a Megaterrain Texture](terrain-import-color-megaterrain.md)
+ [Importing and Exporting Terrain Blocks](terrain-import.md)
+ [Importing Splat Maps](terrain-splat-maps.md)
+ [Terrain FAQs](terrain-troubleshoot.md)

## Creating Terrain

### Creating Terrain

For your environment levels, you can populate the terrain with believable features such as mountains, valleys, lakes, rivers, and roads.

A foremost tool for building terrain from scratch is the Terrain Editor, shown here:

**Topics**
+ [Creating High Quality Terrain](terrain-high-quality.md)
+ [Importing and Exporting Terrain Data](terrain-import-data.md)
+ [Using the Terrain Heightmap](terrain-heightmap-intro.md)
+ [Using Terrain Texture Layers](terrain-texture-layers-intro.md)
+ [Creating Landforms and Topography](terrain-landforms-intro.md)
+ [Creating Bodies of water](terrain-water-intro.md)
+ [Copying and Moving Terrain Areas](terrain-copy.md)

## Terrain Brush Parameters

### Terrain Brush Parameters

Several settings carry over across more than one terrain brush. Reach for the parameters below when you need to dial in the flatten, smooth, and rise/lower brushes.

**Outside Radius**
The outer boundary of the region the terrain brush affects.

**Sync Radius for All Types**
Choose this to apply one common outer-radius value to the flatten, smooth, and rise/lower brushes alike.

**Inside Radius**
The inner boundary of the region the terrain brush affects. The brush works at full strength anywhere inside this radius.

**Hardness**
Governs the shape of the fall-off curve running between the brush's inner and outer radius.

**Height**
On the rise/lower and flatten brushes, the step amount by which each click raises, lowers, or flattens the terrain in the level.

**Enable Noise**
Choose this to introduce random terrain variation into the brush.

**Scale**
Governs how pronounced the noise effect is.

**Frequency**
The rate at which the noise effect is applied.

**Reposition Objects**
Choose this to snap objects back onto the changed terrain. Objects stay on top.

**Reposition Vegetation**
Choose this to snap vegetation back onto the changed terrain. Vegetation stays on top.

## Using the Flatten Brush

### Using the Flatten Brush

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

At a height of your choosing, the Flatten brush levels any stretch of terrain completely. That comes in handy for shaping plateaus, mesas, and buttes, or just for carving out level patches wherever you need them.

**To use the Flatten brush**

1. On the **Terrain** tab of the **Rollup Bar**, choose **Modify**, **Flatten**.

1. Drag the mouse across the level to lay down a flat patch. Flattening happens at whatever **Height** and **Diameter** brush settings are selected.

1. Below **Modify Terrain**, tweak the **Brush Settings** and **Noise Settings** parameters to taste. More detail is in [Terrain Brush Parameters](terrain-landforms-brush-params.md).

## Using the Holes Brush

### Using the Holes Brush

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

The Holes brush punches a geometric gap through both the terrain layer and the visible mesh. Use it to dig craters, sinkholes, caves, and similar spaces below or within the terrain. You can then fill those gaps with objects such as rocks or vegetation.

**To use the Holes brush**

1. On the **Terrain** tab of the **Rollup Bar**, choose **Holes**.

1. Move the **Brush Radius** slider to set how large the hole will be.

1. Choose **Make Hole** to cut the opening.

1. Click in the level to drop the hole. Out of the box, the ocean shows through it.

1. Choosing **Remove Hole** deletes a hole. You can only remove one terrain unit next to terrain that already exists.

## Creating Landforms and Topography

### Creating Landforms and Topography

Within your environment level, you can give the terrain realistic mountains, hills, valleys, and other landforms. The main way to sculpt interesting terrain features and landforms relies on these brushes:
+ **Rise/Lower brush** – Raises and lowers the local terrain height, letting you rapidly form hills, valleys, river beds, and the like.
+ **Flatten brush** – Levels the terrain at a height and diameter you choose. The **Pick Height** feature lets you grab a starting height to flatten from.
+ **Smooth brush** – Eases out sharp gradients across the terrain.
+ **Holes brush** – Cuts holes into the terrain to open up spaces below or within it, such as caves.

The Terrain Editor can also modify the terrain heightmap, though that route is less precise and offers less control than working straight in the viewport within Lumberyard Editor. For details, see [Setting Heightmap Properties](terrain-editor-ref.md).

**Topics**
+ [Using the Rise/Lower Brush](terrain-landforms-rise-lower-brush.md)
+ [Using the Smooth Brush](terrain-landforms-smooth-brush.md)
+ [Using the Flatten Brush](terrain-landforms-flatten-brush.md)
+ [Using the Holes Brush](terrain-landforms-holes-brush.md)
+ [Terrain Brush Parameters](terrain-landforms-brush-params.md)
+ [Creating Roads](terrain-roads-intro.md)

## Using the Rise/Lower Brush

### Using the Rise/Lower Brush

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

Probably the most flexible of the terrain brushes — and frequently the one you reach for first — is the Rise/Lower brush. It lets you sculpt all kinds of macroterrain landforms and features: mountains, hills, cliffs, valleys, riverbeds, and so on. Once you've worked with it, refer to [Using the Flatten Brush](terrain-landforms-flatten-brush.md) and [Using the Smooth Brush](terrain-landforms-smooth-brush.md) for guidance on shaping the form and the overall appearance.

**To use the Rise/Lower brush**

1. On the **Terrain** tab of the **Rollup Bar**, choose **Modify**, **Rise/Lower**.

1. Set the **Height** slider where you want it:
   + Positive values raise landforms above the base level.
   + Negative values sink valleys and other landforms below the base level.

1. Move the **Outside Radius** and **Inner Radius** sliders (and the gap between their values) to govern how steep the terrain becomes.

1. Drag the mouse around the level until you get the result you want.

1. Below **Modify Terrain**, tweak the **Brush Settings** and **Noise Settings** parameters to taste. More detail is in [Terrain Brush Parameters](terrain-landforms-brush-params.md).

1. To finish, choose **Terrain**, **Modify** or hit **Esc**.

## Using the Smooth Brush

### Using the Smooth Brush

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

Sharp gradients in the terrain — mountainsides, cliffs, lake beds, and the like — get softened by the Smooth brush. It averages each spot's height against the surrounding terrain to yield a gentler surface.

**To use the smooth brush**

1. On the **Terrain** tab of the **Rollup Bar**, choose **Modify**, **Smooth**.

1. Drag the mouse over the level to apply the smoothing.

1. Below **Modify Terrain**, tweak the **Brush Settings** and **Noise Settings** parameters to taste. More detail is in [Terrain Brush Parameters](terrain-landforms-brush-params.md).

1. To finish, choose **Terrain**, **Modify** or hit **Esc**.

## Preparing the River Terrain

### Preparing the River Terrain

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

A river calls for a bed and walls, which you carve as a depression in the terrain. The rise/lower terrain brush handles this.

For a riverbed and walls that read as realistic, keep the river's walls higher than its starting (first) point along the whole length of the river.

**To create the riverbed and walls**

1. On the **Terrain** tab of the **Rollup Bar**, choose **Modify**, **Rise/Lower**.

1. Set the **Outside Radius** slider to suit how wide the riverbed should be.

1. Set the **Height slider** to a negative value to establish the riverbed's depth.

1. Tune the rest of the terrain brush settings to refine how the riverbed looks. More detail is in [Terrain Brush Parameters](terrain-landforms-brush-params.md).

1. In your level, place the mouse at the river's head, then drag to set its direction and course. Let go of the mouse where the river ends.

## Adjusting River Spline Geometry

### Adjusting River Spline Geometry

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

You can fine-tune a river's geometry with precision — it's just a matter of editing the spline points and parameters.

**To adjust river spline parameters**

1. On the **Objects** tab of the **Rollup Bar**, choose **Misc**, **River**.

1. Beneath **Spline Parameters**, choose **Edit**, then do any of these to the river in your level:
   + Drag a point to move it.
   + Hold **Ctrl** and click the spline where you want a new point added.
   + Double-click a point to delete it.
   + Select a point and change its **Angle** value to alter the angle there.
   + Select a point, uncheck **Default width**, and change the **Width** value to alter the width there.

**Tip**
You can also reposition any spline point. Just select a point and use the **X, Y, Z**, and **XY** axis-lock buttons at the top of Lumberyard Editor.

## Splitting and Merging Rivers

### Splitting and Merging Rivers

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

A river can be split into pieces, and two rivers can be joined into one.

**To split or merge rivers**

1. On the **Objects** tab of the **Rollup Bar**, choose **Misc**, **River**.

1. Beneath **Spline Parameters**, choose **Edit**, then do either of these in your level:
   + To break a river apart, pick the point you want and choose **Split**.
   + To join two rivers, pick the end point of one and the start point of the other. Then choose **Merge**.

## Adjusting Road Spline Geometry

### Adjusting Road Spline Geometry

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

You can fine-tune a road's geometry with precision by editing its spline points and parameters.

**To adjust road spline parameters**

1. On the **Objects** tab of the **Rollup Bar**, choose **Misc**, **Road**.

1. Beneath **Spline Parameters**, choose **Edit**, then do any of these to the road in your level:
   + Drag a point to move it.
   + Hold **Ctrl** while you click the spline where you want a new point added.
   + Double-click a point to delete it.
   + Select a point and change its **Angle** value to alter the angle there.
   + Select a point, uncheck **Default width**, and change the **Width** value to alter the width there.

## Splitting and Merging Roads

### Splitting and Merging Roads

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

A road can be split into pieces, and two roads can be joined together.

**To split or merge roads**

1. On the **Objects** tab of the **Rollup Bar**, choose **Misc**, **Road**.

1. Beneath **Spline Parameters**, choose **Edit**, then do the following to the road in your level:
   + To break a road apart, pick the point you want and choose **Split**.
   + To join two roads, pick the end point of one and the start point of the other. Then choose **Merge**.

## Importing Splat Maps

### Importing Splat Maps

A splat map is an 8-bit monochrome bitmap `.bmp` file carrying weight data for every vertex across a terrain map. To make one, use a DCC tool — World Machine's Splat Converter, for instance.

In Lumberyard, every splat map operation runs through the **Terrain Texture Layers** editor.

**To import splat maps**

1. From Lumberyard Editor, pick **Tools**, **Other**, [**Terrain Texture Layers**](terrain-texture-layers-intro.md).

1. Inside the **Terrain Texture Layers** editor, under **Layer Tasks**, tie each splat map to a texture layer: pick a layer, then choose **Assign Splat Map**.

1. At the prompt, pick a `.bmp` file. Assigning a splat map path to a layer is optional, but you can't assign more than one path to it.

1. Under **Layer Tasks**, choose **Import Splat Maps**. This wipes the terrain's current weight map and rebuilds it from the chosen splat maps.

1. From **Lumberyard Editor**, pick **Game**, **Terrain**, **Generate Terrain Texture**.

**Note**
Masking can't be applied to a splat map you've imported.

## Exporting Terrain Texture Layers

### Exporting Terrain Texture Layers

You can export a terrain texture layer so that it's available for reuse across several levels.

**To export a terrain texture layer**

1. From Lumberyard Editor, pick **Tools**, **Other**, **Terrain Texture Layers**.

1. Choose **File**, **Export Layers**.

1. Type a file name, choose a directory path for the exported file, and then choose **Save**.

## Changing Terrain Tile Resolution

### Changing Terrain Tile Resolution

A terrain layer can be split into several tiles, and each tile can be painted at a resolution anywhere from 64x64 to 2048x2048 kilometers. Higher resolutions make the transitions between terrain texture layers softer.

When you know players will linger in particular parts of a level — and thus get a longer look at the terrain — you can conserve resources by raising the resolution only in those spots. The process has two steps:

First you subdivide the texture layer, and then you change individual tile resolutions, as shown below:

**To subdivide the terrain texture layer**

1. From Lumberyard Editor, pick **Tools**, **Other**, **Terrain Texture Layers**.

1. Choose **File**, **Refine Terrain Texture Tiles**. The layer now splits into 2x2 (4) tiles.

1. Do step 2 again. The layer now breaks into 4x4 (16) tiles.

1. Only repeat as far as you need, since there's no way to undo this and cut the tile count back.

**To change terrain tile resolution**

1. From Lumberyard Editor, pick **Game**, **Terrain**, **Export/Import Megaterrain Texture**.

1. In **Terrain Texture**, choose the tile whose resolution you want to change. Then choose **Change tile resolution**.

1. Pick a new resolution and then choose **OK**. Choose **Close**.

## Preparing the Terrain

### Preparing the Terrain

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

For any water volume — lakes, ponds, reservoirs — you first have to lower and sculpt the terrain so it can hold the water. As you shape the bottom and walls of your water body, weigh how deep it goes, what outline it takes, and how its surrounding landform edges fall away.

For rivers, see [Preparing the River Terrain](terrain-rivers-prep-terrain.md).

**To prepare the terrain for bodies of water**

1. On the **Terrain** tab of the **Rollup Bar**, choose **Modify**, **Rise/Lower**.

1. Set the **Outside Radius** value to match the water volume's widest point.

1. Set the **Height** value to a negative number for the water volume's depth.

1. Tune the rest of the terrain brush settings to refine how the walls look. More detail is in [Terrain Brush Parameters](terrain-landforms-brush-params.md).

1. Drag across your level to block in the form. Let go of the button and do it again wherever needed.
