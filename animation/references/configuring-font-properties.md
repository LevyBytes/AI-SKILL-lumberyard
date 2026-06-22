# Configuring Font Properties, Using Parameters To Adjust The Animation During Runtime, Using Actor Lods To Optimize Game Performance, Adding Touch Collision Bending Effects ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Configuring Font Properties; Using Parameters to Adjust the Animation During Runtime; Using Actor LODs to Optimize Game Performance; Adding Touch \(Collision\) Bending Effects; Using SpeedTree 8 for Lumberyard.

## Configuring Font Properties

### Configuring Font Properties

You set how your UI font looks by configuring various properties that govern its appearance and use.

Those properties live in the `.font` file, an XML file. The example below is the default UI font XML, found at `Engine/Fonts/default-ui.font`.

```
<fontshader>
    <font path="Vera.ttf" fontsize=“32“/>
    <effect name="default">
        <pass>
        </pass>
    </effect>
    <effect name="drop_shadow">
        <pass>
        </pass>
        <pass>
            <color r="0" g="0" b="0" a="1"/>
            <pos x="1" y="1"/>
        </pass>
</effect>
</fontshader>
```

This default UI font XML draws on the Vera font. It sets up a font texture able to hold 128 unique characters or glyphs at 32x32 pixels each. Two representations are defined, tagged `default` and `drop_shadow`. Under `default`, the font renders straight. Under `drop_shadow`, the font first renders straight, then a second pass renders it in black offset 1 pixel from the first—producing a simple character shadow.

**Note**
A font can belong to a font family (with a `.fontfamily` extension), though a standalone font outside any family works too. For more on font families, see [Creating Font Families](ui-fonts-create-font-families.md).

Use these tags, attributes, and values to define your font's key features.

| Tag | Description | Attributes |
| --- | --- | --- |
| font | Carries the essential attributes—asset path, size, and the font's remaining qualities. | See [Font Tag Attributes](#tag-font-attributes). |
| effect | Serves as the parent for its pass children. Groups the pass tags that make up the effect. | name – Name of the effect. |
| effectfile | Names the path to an XML file holding effect tags. | path – String giving the path to an XML file with effect tags. |
| pass | A child of the `effect` tag. A single `effect` can carry several `pass` children. Defines one render pass of the text with various parameters affecting how it renders. Stacking `pass` tags layers their effects for a distinctive look. | Has no attributes. Acts as parent to the child tags below, which set up text effects. |
| color | A text effect that is a child of the pass tag. Sets the text color. | Uses the following attributes to set the effect's intensity with floating-point values. Minimum: `0.0` Maximum: `1.0f` |
| pos or offset | A text effect that is a child of the pass tag. Sets where the text sits. | Uses the following attributes to set text position with integer values: |
| blend or blending | A text effect that is a child of the pass tag. Sets the text's alpha blending behavior. | Uses the following attributes to set the text's alpha blending behavior: Uses the following values for the `src` and `dst` attributes: Uses the following values for the `type` attribute: |

### Font Tag Attributes

`Font` tag attributes pin down a font's critical attributes—where the TTF/OTF display asset sits, along with others that bear on render quality.

**Note**
Most of these attributes bear directly on font rendering quality. For more, see [Configuring Font Rendering Quality](ui-fonts-rendering.md).

| Attribute | Example | Description |
| --- | --- | --- |
| path |  | Type: String Path to the TTF or OTF font file asset. |
| fontsize | < ... fontsize="32"/> | Type: Integer Sets, in pixels, the square dimension of each glyph (character) slot held within the font texture. Match it to the rendering size for pixel-perfect quality. |
| w | < ... w="512" h="256" /> | Type: Integer Sets, in pixels, the width of the font texture. |
| h | < ... w="512" h="256" /> | Type: Integer Sets, in pixels, the width of the font texture. |
| widthslots |  | Type: Integer Default: 16 Sets how many character or glyph slots run along the font texture's X axis. Here the texture is 512x512 with width and height slots both at 8, giving each character a 64x64 space. |
| heightslots | < ... widthslots="8" heightslots="8" /> | Type: Integer Default: 8 Sets how many character or glyph slots run along the font texture's y-axis. |
| sizeratio | < ... sizeratio="0.6" /> | Type: Float Default: 0.8 Scales characters or glyphs uniformly as they render into the font texture. The default is usually best; adjust it for fonts with odd proportions, such as very tall or very wide ones. |
| sizebehavior | < ... sizebehavior="rerender" /> | Type: String Value: rerender Re-renders text at its new size. Sharpens font quality when the rendered text size differs from the texture's glyph slot size. As text size shifts, a plain scale transform applies, and quality drops noticeably whether text grows or shrinks. Re-rendering can recover that quality, depending on the font. Because re-rendering costs time, it's a poor fit for cases like animated text that resizes constantly. |
| hintbehavior | < ... hintbehavior="nohinting" /> | Type: String Sets the font's hinting properties. Possible values: |
| hintstyle | < ... hintstyle="light" /> | Type: String Sets how hinted text looks. Possible values: |
| smooth | < ... smooth="blur" smooth_amount="3" /> | Type: String Sets the smoothing applied to the font. How much smoothing applies is set by the `smooth_amount` attribute. Possible values: |
| smooth_amount | < ... smooth="supersample" smooth_amount="1" /> | Type: Integer Sets how much smoothing applies to the font. Which kind of smoothing applies is set by the `smooth` attribute. |

## Using Parameters to Adjust the Animation During Runtime

### Using Parameters to Adjust the Animation During Runtime

You can tune the **SimulatedObject** node's animation at runtime. The way to do it is to build a **Parameter** node and wire it to the node in the anim graph. Skip that and the **SimulatedObject** node falls back on whatever properties you set in the **Attributes** panel.

**To adjust the animation during runtime**

1. In the **Parameters** panel, click the **+** icon and choose **Add parameter**.

1. Fill in the values below.

1. For **Value type**, pick **Float (slider)**.

1. For **Name**, type **Stiffness**.

1. For **Default**, type **1.0**.

1. For **Minimum** to **1.0**.

1. For **Maximum**, type **100**.
**Example**

Your parameter ought to resemble the following.

1. Click **Create**.

1. Run through **Steps 2** and **3** again, but set **Name** to **Gravity**, **Default** to **1.0**, **Minimum** to **0**, and **Maximum** to **5**.

1. Run through **Steps 2** and **3** again, but set **Name** to **Damping**, **Default** to **1.0**, **Minimum** to **1**, and **Maximum** to **100**.

1. Run through **Steps 2** and **3** again, but set **Name** to **Weight**, **Default** to **1**, **Minimum** to **0**, and **Maximum** to **1**.
**Example**

Your parameters ought to resemble the following.

1. In the **Anim Graph** grid, right-click and choose **Create Node**, **Sources**, **Parameters**.

1. On the **Parameters0** node, wire the **Stiffness** output to the **Stiffness factor**, the **Gravity** output to the **Gravity factor**, and so on for the rest.
**Example**

Your graph ought to resemble the following.

1. Play the anim graph and drag the **Parameters** sliders to watch your changes take effect.

**Note**
The simulated object, simulated joints, and anim graph parameters share these properties: **Stiffness**, **Gravity**, **Damping**
As you adjust them, the **Animation Editor** computes the results from the following:
Stiffness factor parameter `X` simulated object stiffness `X` simulated joint stiffness
Gravity factor parameter `X` simulated object gravity `X` simulated joint gravity
Damping factor parameter `X` simulated object damping `X` simulated joint damping

## Using Actor LODs to Optimize Game Performance

### Using Actor LODs to Optimize Game Performance

Levels of detail (LODs) give you a way to tune how efficiently a game renders. The payoff is largest in big in-game worlds, where hardware, frame rate, and real-time rendering ceilings all impose hard limits. By showing progressively coarser geometry on objects that sit farther from the camera, LODs cut draw calls and lift performance. Lower LODs cut draw calls even further by collapsing several textures down into a single one.

**Topics**
+ [Using Actor LODs in Lumberyard](#optimize-character-fbx-settings-lod-in-lumberyard)
+ [Using Digital Content Creation Tools to Create LODs](#using-dccs-to-create-lods-for-character-fbx-settings)
+ [Using the FBX Settings Tool to Check LODs](#using-fbx-settings-tool-to-check-lods-character-fbx-settings)
+ [Adding Actor LOD to a Level in Lumberyard](#adding-actor-lod-to-a-level-in-lumberyard)
+ [Adding the Simple LOD Distance Component](#adding-simple-lod-distance-component)

### Using Actor LODs in Lumberyard

Beyond an actor's base mesh, Lumberyard lets you attach as many as five actor LODs. The most detailed level is an LOD of `1`, while an LOD of `5` carries the least. From one level to the next, vertex counts usually drop by about half and the material count shrinks as well.

### Features

Skinned meshes, skeletons, and materials or textures can all carry actor LODs in Lumberyard. The engine handles the following:
+ Supplies a **Simple LOD Distance** component for rendering the various LODs.
+ Pulls skinned mesh LODs in from one FBX file and imports them.
+ Fills in skinned mesh LODs automatically when they follow a soft naming convention.

### Requirements and Limitations

Keep these requirements in mind:

**Skinned Meshes**
+ Every LOD mesh has to skin to the same skeleton, though the choice of which bones to skin to is yours.

**Skeletons**
+ Build a separate skeletal hierarchy if you want each LOD mesh skinned to its own skeleton.
+ Across every LOD, the skeleton hierarchy has to stay identical. Strip leaf bones first, then work your way up the chain.
+ Bones in the middle can't be removed at lower LODs. As an example, with `Spine1`, `Spine2` and `Spine3` at an `LOD` of `1`, deleting `Spine2` while keeping `Spine1` and `Spine3` isn't allowed.

**Materials or Textures**
+ A separate material group is needed for each actor.
+ Author a material LOD using the same process you'd follow for any static-mesh material.

### Using Digital Content Creation Tools to Create LODs

When you author actor LODs inside a DCC tool such as Autodesk Maya or Autodesk 3ds Max, either of these two approaches works:
+ Soft naming conventions
+ LOD groups
**Important**
At present, only skeletons built with LOD groups are supported by Lumberyard.

**To use the soft naming convention to create LODs**

1. Build an actor that has several LOD meshes, tagging each LOD mesh's name with a suffix at its end. Examples appear in the table below.
****
[[See the AWS documentation website for more details]]

For more information, see [FBX soft naming conventions](fbx-settings-soft-naming.md).

1. Export the meshes to FBX format so they're usable in Lumberyard by following the steps in [Customize FBX asset export with FBX Settings](fbx-intro.md).

**To use LOD groups to create actor LODs**
+ Build an actor with several LOD meshes by parenting the skeleton and the LOD meshes under an empty LOD group. The example below is a skeleton built with an LOD group and brought into Lumberyard.
![[Skeleton created as an LOD group]]

### Using the FBX Settings Tool to Check LODs

Once your `.fbx` file is exported to Lumberyard, proceed as follows:

**To use the FBX Settings to check LODs**

1. From Lumberyard Editor, choose **Tools**, **Asset Browser**.

1. Give the `.fbx` file a right-click and pick **Edit Settings**. A **Level of Detail** modifier listing the extra LOD meshes appears in the **FBX Settings** tool.

![[LOD entries in the FBX Settings tool]]

The **FBX Settings** tool lets you confirm that your LODs came in correctly. For now you can also deselect a mesh or skeleton on a per-LOD basis, but moving a mesh or skeleton across a level, or adding a fresh one to a level, isn't possible.

### Adding Actor LOD to a Level in Lumberyard

Once your LODs are imported into Lumberyard Editor, an actor LOD can be placed into a level.

**To add an actor LOD to a level in Lumberyard**

1. From Lumberyard Editor, choose **Tools**, **Asset Browser**.

1. Drag the exported `.fbx` file into the viewport after selecting it. Within the **[Actor](component-actor.md)** component that shows up in the **Entity Inspector**, the LOD asset lives in a shared material file holding several materials.

1. Preview the LODs by changing the **LOD Level** number on the **Actor** component.

**Example**

![[LOD material file in the Actor component in the Entity Inspector.]]

### Notes
+ Only a single material group per actor is supported in Lumberyard.
+ Write the material definition (`.mtl`) file so that every actor LOD submaterial sits inside that one `.mtl` file.
+ When authoring in Maya, you're free to give each LOD mesh its own shader or to reuse one shader across all of them.

### Adding the Simple LOD Distance Component

For Lumberyard to render levels of detail, the **Simple LOD Distance** component has to be added to your level. What this component does is run a basic LOD distance check. The LOD distance marks how far the active level of detail has to extend before it swaps to the next LOD, and each distance has to exceed the one before it.

**To add the Simple LOD Distance component to your level**

1. From Lumberyard Editor, choose **Tools**, **Entity Inspector**.

1. Inside **Entity Inspector**, click **Add Component**.

1. Within the **Animation** section, select the **Simple LOD Distance** component.

1. Either enter an LOD distance or accept the default.

1. Zoom out in the viewport. Watch the actor mesh shift at each level of detail as the configured LOD distance is hit.

## Adding Touch \(Collision\) Bending Effects

### Adding Touch (Collision) Bending Effects

Touch bending mimics a player making contact with, brushing past, and otherwise interacting with vegetation. Reach for it on bushes, branches, bendy trees, and the larger stemmed leaves.

To get going with touch bending vegetation in your game, you need mesh assets for your vegetative pieces in FBX format. Most 3D modeling software packages can export FBX files.

Each individual vegetation element requires:
+ The FBX file that represents the vegetation asset as a mesh
+ A cube-shaped proxy mesh standing in as the collision "trigger volume"
+ A skeleton (a tree of joints) that lays out the branches along with the skinning data

How these 3 pieces show up in the Lumberyard interface after the main vegetation object mesh (as FBX) is imported is shown in the figure below.

![[How touch bending vegetation is managed within Lumberyard]]

**Topics**
+ [Vegetation FBX Mesh](#vegetation-bending-touch-fbx)
+ [Cube Collision Proxy Mesh](#vegetation-bending-touch-collision-cube)
+ [Vegetation Skeleton](#vegetation-bending-touch-skeleton)
+ [Debugging and Performance Tips](#vegetation-bending-touch-debugging-and-perf)

### Vegetation FBX Mesh

Plenty of the usual digital content creation tools can push an FBX mesh into Lumberyard, and an existing .fbx asset file works as a source too.

To dig deeper into handling FBX meshes inside Lumberyard, read [Customize FBX asset export with FBX Settings](fbx-intro.md).

### Cube Collision Proxy Mesh

A plain primitive, the cube proxy mesh marks when a collision (a "touch") happens between the vegetation object and another physical entity. Import it as an FBX mesh, and naming that mesh ***_touchbend** (for example, **proxy_touchbend**) lets the FBX pipeline recognize it automatically as the trigger volume.

Cube-shaped and large enough to enclose the main mesh, this mesh serves as a trigger volume at runtime. Any time a physical entity steps into that volume during your game's inner loop, the Lumberyard engine spawns a "skeleton" structure built from dynamic rigid bodies (segments) linked together through joints (D6Joints in PhysX, specifically). That structure acts like a terrain-anchored skeleton that passively responds to physical entities shoving through it.

### Vegetation Skeleton

To anyone using standard digital content creation (DCC) tools such as Maya, 3D Studio, or Blender, this portion of the asset is simply joints arranged in a parent-child relationship. The skeleton skins the main mesh and gives it a binding pose.

**Limitations:**

A skeleton is capped at 128 joints.

**Naming Convention Requirements:**

Joints have to obey the naming convention "**branch`N_M`", with N and M being positive integers that begin at 1. Below is an example of the joint structure and its naming:

![[Defining and managing a tree of joints for touch bending behaviors]]

**Note**
As a convenience, the root joint's name may carry a "_touchbend" postfix (for example, "branch1_touchbend") to signal the FBX pipeline that the asset serves touch bending rather than a conventional animated character.

### Debugging and Performance Tips

Within Lumberyard Editor, the Rollup Bar (LEGACY) UI lets you instantiate or paint static touch-bendable vegetation.

![[Painting Touch Bendable Vegetation with Lumberyard]]

What's shown above works exactly like painting any other vegetation object. Just confirm that the CGF file you pick originates from an FBX asset exported as Touch Bendable Geometry.

As an alternative, Dynamic Vegetation planting is available with help from the Vegetation Gem.

**Improving performance**

A handful of CVARs exist for tuning the performance of touch-bendable vegetation.

****

| CVAR | Description |
| --- | --- |
| **e_CullVegActivation** | Maximum distance, in meters, from the camera for a touch bendable vegetation node to be considered for bending. The default value is 50 meters. In many cases, this value can be reduced to 12m and still provide good results and higher performance. Setting this value to 0 indicates that there is no activation limit. |
| **e_FoliageBranchesTimeout** | Lifetime, in seconds, of touch bending physics simulation after the last time a vegetation object was touched by another physical entity. The default value is 4 seconds. |
| **physx_Debug** | Set this CVAR to 1 to enable the drawing of PhysX rigid bodies and trigger volumes when debugging. This allows you to view the interactions during run time and check for unexpected behaviors during object interactions. The example pictures below show the trigger volume at the time it is first touched by a spherical collider. In the next frame, a tree of capsules is created dynamically and its realtime movement is fed into the renderer for skinning. This tree of capsules will remain alive in PhysX memory for **e_FoliageBranchesTimeout** seconds unless another collision occurs during that window, in which case the window will reset. |

![[Enabling PhysX rigid bodies and trigger volumes for debugging]]

## Using SpeedTree 8 for Lumberyard

### Using SpeedTree 8 for Lumberyard

SpeedTree 8 for Lumberyard is a procedural vegetation modeler that leans on Lumberyard's native vegetation tools. With it you can build and rapidly iterate on trees, bushes, strange alien foliage species, and other plant life.

Thanks to the SpeedTree integration, adding level of detail (LOD) is a straightforward workflow, and you can preview wind accurately because Lumberyard's wind physics are wired right into the app.

Meshes and materials get exported from the SpeedTree modeler straight into your game project, after which you use them exactly as you'd use any other mesh or vegetation object.

![[Image NOT FOUND]]

Download [SpeedTree 8 for Lumberyard].

**Note**
Downloading SpeedTree 8 for Lumberyard requires you to set up a SpeedTree account and activate your license first.

View the [SpeedTree 8 documentation].
