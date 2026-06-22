# Using Dynamic Content Manager, Actor, Setting Up Actor Entities, Animgraph ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Using Dynamic Content Manager; Actor; Setting Up Actor Entities; AnimGraph; Anim Graph Net Sync; Area Light; Component Reference.

## Using Dynamic Content Manager

### Using Dynamic Content Manager

Through AWS, the pairing of the Dynamic Content Cloud Gem with its Dynamic Content Manager lets you run your game's dynamic content updates. What the Manager does is build manifests and packages, slot files into those packages, and push the manifest plus the packages up to the AWS Cloud — keeping your clients stocked with the newest content for your game.

**Topics**
+ [Managing Dynamic Content Packages](cloud-canvas-cloud-gem-dc-managing-packages.md)
+ [Updating Dynamic Content](cloud-canvas-cloud-gem-dc-updating.md)
+ [Using the Dynamic Content Command Line](cloud-canvas-cloud-gem-dc-lmbr-aws.md)
+ [Testing the Dynamic Content System](cloud-canvas-cloud-gem-dc-testing.md)
+ [Dynamic Content Engineering Details](cloud-canvas-cloud-gem-dc-engineering.md)

**Prerequisites**
This tutorial takes the following as given:
+ Your Lumberyard project has the Dynamic Cloud Gem turned on (in the [Project Configurator](configurator-intro.md), pick **Cloud Gem Dynamic Content**).
+ You've stood up a project stack and a deployment stack in [Cloud Canvas Resource Manager](cloud-canvas-ui-rm-overview.md) carrying the `CloudGemDynamicContent` resource group.

**Note**
Without a deployment that includes the `CloudGemDynamicContent` resource group, the **Dynamic Content Manager** interface stays greyed out.

**To use the Dynamic Content Manager to upload dynamic content**

1. From Lumberyard Editor, choose **AWS**, **Cloud Canvas**, **Dynamic Content Manager**.
![[Dynamic Content Manager]]

1. Within **Dynamic Content Manager**, click **Create a new manifest**.
![[Create a manifest]]

A manifest is the file that tracks which dynamic content files you ship to customers. What it records is:
   + Which content files have changed on your machine
   + Which files belong to any file packages
   + How your local packages differ from the cloud packages staged for delivery to customers
   + Which operating systems and devices this manifest targets

Make as many manifests as you need. For instance, you might build dedicated manifests for distinct asset types.

1. Pick a name for the manifest. Let the name signal what the manifest is for.

1. Select whichever target operating systems and devices you'd like this manifest to cover.

1. A freshly created manifest starts out empty, holding no files or packages.
![[Add files]]

Click **Add Files** or **Add Folder** and pick one of the target operating systems.
![[Select OS]]

1. From the file browser, pick the files you'd like to put into the manifest.
![[Choose files for the manifest]]

Since the raw assets may not be in a shape your game can read, the file browser opens straight to your game project's asset cache. Your game's OS, for example, might call for textures in `.dds` format while the source asset for a texture is a `.png` file. Because the Asset Processor converts files into the right format and tucks them into the asset cache, the asset cache is the safest place to grab from. That said, if you've processed assets somewhere else on your file system, nothing stops you from pulling those in.

**File Warnings**
Should the files you picked be unsupported by either the current manifest or the OS you selected, you get a warning to that effect.
![[Operating system not supported]]

Should the files you picked be absent from your game project's asset cache (and so never run through the Asset Processor), you get notified of the error.
![[Selected files not in asset cache]]

1. The files you added to the manifest appear in the left pane of **Dynamic Content Manager**. You can add files for various target operating systems and order them by name, OS, or status. With some files in the file manager, select one or more and remove them — either by right-clicking them or by clicking **Remove Files**.
![[Create a new package]]

A package can now be attached to the manifest.

Click **New Package**.

1. Give the package a name and choose its operating system or device type.
![[New package name]]

1. The new package turns up in the right pane of **Dynamic Content Manager**. You can order the packages by column.
![[New package created]]

Every package lives in a `.pak` file — the archived format Lumberyard relies on for its shipped game assets. A manifest can hold one or more packages, and the same file may be assigned to several packages. That comes in handy when you've got shared files alongside OS- or device-specific files that all need to ship in a single package, or when you want to bundle items that might have assets in common.

1. Put files into the package you created by dragging them from the manifest on the left over to the package on the right. Several files can be dragged into the same `.pak` file at once.
![[Add files from the manifest to the package]]

Operating-system- or device-specific files may only be dragged into a package of that same OS type. Drag several files into a package whose OS type doesn't line up with theirs, and Lumberyard warns you about the mismatched files.
![[Incompatible file alert]]

The icons shown in the **Packages** pane are explained below.
****
[[See the AWS documentation website for more details]]

**Notes**
   + Individual files can be removed from a package, but to guard against accidental removal you're held to one file at a time.
   + **Dynamic Content Manager** can also delete packages, yet deleting one leaves the staged packages in the cloud untouched. Clearing staged packages from the cloud requires the web-based Cloud Gem Portal that runs the service side of a cloud gem.

1. Whenever you like, you can switch which operating systems or devices the current manifest is aimed at.

1. Click the settings button and pick **Change Target Platforms**.
![[Change target OSes]]

1. Pick the operating systems or devices you want. Leave them all unselected and every supported operating system and device gets added.
![[Choose target operating systems and devices]]

Once you revise the target operating systems and devices, **Dynamic Content Manager** narrows its listing to only the files and packages for the ones you chose. Files and folders can be added solely for the selected target OS or device.
![[OS-specific files]]

1. Once you're set, click **Upload Packages**.

1. (Optional) To put a signature on your packages, check **Sign packages with security key**.
![[Sign packages with security key]]

1.  Haven't generated key pairs yet? Click **Next** to make a new key pair, then click **Continue**.
![[Generate new keys]]

The file menu lets you generate a new key pair whenever you want, too.
![[Generate a key pair from the file menu]]

1. With the new key pair in hand, click **Upload**. This both builds the package files on your machine and sends them up to your private staging bucket in the AWS Cloud.
![[Upload]]

Progress messages for the upload run along the main window's status bar.
![[Upload process messages]]

Which package is currently uploading is signaled by an animation in the **S3 Status** column.
![[Upload process indicator]]

The packages then show up in the Cloud Gem Portal's **Dynamic Content** section, where Lumberyard tags them **Private** by default. Whenever you're ready, promote the packages to the **Public** stage so game clients can download them. For the details of that step, see [Managing Dynamic Content Packages](cloud-canvas-cloud-gem-dc-managing-packages.md).

## Actor

### Actor

****

| --- |
| This feature is in [preview] release and is subject to change.  |

The **Actor** component is how you build characters for your game. Once your character files are imported from your DCC tool into Lumberyard, you can make an entity and attach the **Actor** component to it. A controllable game character, for instance, requires an **Actor** component.

So that the **Actor** component functions correctly, you must additionally include one of these:
+ **[Simple Motion](component-simple-motion.md)** component – Drives your actor with a single motion.
+ **[AnimGraph](component-animgraph.md)** component – Drives your actor's behavior through an animation graph.

**Topics**
+ [Actor Component Properties](#component-actor-properties)
+ [Using Multiple Skin Attachments for an Actor](component-actor-multiple-skin.md)
+ [Setting Up Actor Entities](component-actor-component-entity-setup.md)

### Actor Component Properties

The **Actor** component has the following properties.

****

| Property | Description |
| --- | --- |
| **Actor asset** | Names the actor file you want added to your entity. |
| **LOD Materials** | Names the material tied to your actor asset. |
| **Attachment type** | The **Actor** component has the following attachment types: [[See the AWS documentation website for more details]] |
| Draw skeleton | Controls whether the character's joints show. |
| Draw character | Controls whether the character's mesh shows. |
| Skinning method | Names which skinning method the actor uses. You can choose the following options: [[See the AWS documentation website for more details]] |

## Setting Up Actor Entities

### Setting Up Actor Entities

Once your skinned meshes are set up as actors, you can build your actor entities. From there you parent the attachments onto the main entity and align them with the primary actor.

**To create actor entities**

1. From the **Asset Browser**, drag the main actor file along with its attachment actor files into the viewport.

Lumberyard automatically turns each file into its own actor component entity.

1. Within the **Entity Outliner**, drag the attachment entities onto the main entity; doing so parents the attachment actor entities to the main actor entity.
**Note**
The attachment entities might not align with the main entity. The next step takes care of that.
**Example**

1. To line up a child with its parent, select a child (attachment) entity and then, in the **Entity Inspector**, set the **Translate** values to `0`. Do the same for any remaining child entities.

The attachments now align with the main actor entities.

1. For each child entity, do the following:

1. In the **Actor** component, set **Attachment type** to **Skin attachment**.

1. For **Target entity**, click the picker icon and then pick the primary actor that the skinned mesh attaches to (for example, the **cowboyactor**).

Your component entity setup is now finished. As your primary actor animates, the extra skinned mesh attachments move along with the primary actor skeleton.

## AnimGraph

### AnimGraph

****

| --- |
| This feature is in [preview] release and is subject to change.  |

The **AnimGraph** component lets you give your character an animation graph and a motion set. Attach it to the [Actor](component-actor.md) component to steer character behavior from an animation graph. When a single motion is all you need, turn to the [Simple Motion](component-simple-motion.md) component instead.

### AnimGraph Component Properties

The **AnimGraph** component has the following properties:

**Anim graph**
Lets you pick the animation graph built in the Animation Editor.

**Motion set asset**
Lets you pick the motion set built in the Animation Editor.

**Active motion set**
Lets you pick the motion set built in the Animation Editor.

**Parameters**
Shows the parameters that were created with the Animation Graph.

## Anim Graph Net Sync

### Anim Graph Net Sync

The [AnimGraph](component-animgraph.md) component, which gives a character an animation graph and a motion set, won't sync its parameters over the network on its own. Lumberyard's [GridMate networking system](network-intro.md) gives a server an authoritative means of replicating those parameters. That replication makes a character's movements on the server show up identically on every client connected to it.

To set up the replication, use Lumberyard's **Anim Graph Net Sync** component, which ships with the [EMotion FX Animation](gems-system-gem-emotionfx-animation.md) gem. The **Anim Graph Net Sync** component depends on the [Network Binding](component-network-binding.md) component and can be added to any entity carrying the **AnimGraph** component.

For more information, see [Synchronizing Animations Across a Network](network-synchronizing-animation.md).

## Area Light

### Area Light

Add the **Area Light** component to an entity to illuminate an area.

The **Area Light** component has the following settings:

**Visible**
Shows the light.

**On initially**
The light starts out on by default once created.

### General Settings

See the following general settings:

**Color**
The color of the light.

**Diffuse multiplier**
Controls the intensity of the diffuse color.

**Specular multiplier**
Controls the intensity of the specular highlight.

**Ambient**
The light works as a multiplier applied to cubemap values.

### Area Light Settings

See the following area light settings:

**Area width**
Width of the area light in meters.

**Area Height**
Height of the area light in meters.

**Max Distance**
The farthest distance, in meters, that the area light reaches.

**FOV**
Field of View (FOV) in degrees.

### Options

See the following options:

**View distance multiplier**
Tunes the maximum view distance. For instance, **1.0** keeps the default while **1.1** reaches 10% beyond it.

**Minimum spec**
The lowest specification value at which the light turns on.

**Cast shadow spec**
The lowest specification at which shadows are cast.

**Voxel GI mode**
How the light interacts with voxel global illumination (GI). Pick **None**, **Static**, or **Dynamic**.

**Use VisAreas**
The light respects visible areas. Leave it unselected and the light disregards them.

**Indoor only**
The light renders indoors only.

**Affects this area only**
The light reaches only the immediate area.

**Volumetric fog only**
The light touches only volumetric fog.

**Volumetric fog**
The light touches both volumetric fog and the surrounding area.

### Shadow Settings

See the following shadow settings:

**Terrain Shadows**
Adds the terrain to this light's shadow casters.

### Animation

See the following animation settings:

**Style**
Type a number to pick a preset light animation curve, defined in the `Light.cfx` file, to play. Valid values run **0** to **48**. Values **40** through **48** are also available for testing and debugging.

**Speed**
A multiple of the base animation rate. A value of **2.0**, for example, runs an animation at double speed.

**Phase**
Where the animation starts, from **0** to **1**. A value of **0.1** begins 10% of the way in. You can use this, for instance, to keep lights that share a scene and the same animation from animating in lockstep.

### EBus Request Bus Interface

Use the following request functions with the EBus interface to communicate with other components of your game.

For more information about using the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### SetLightState

Turns the light on or off.

**Parameters**
`On` or `Off`

**Return**
None

**Scriptable**
Yes

### TurnOnLight

Turns the light on.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### TurnOffLight

Turns off the light.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### ToggleLight

Toggles the light state from on to off, or off to on.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### EBus Notification Bus Interface

Use the following notification functions with the EBus interface to communicate with other components of your game.

For more information, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### LightTurnedOn

Sends a signal when the light is turned on.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### LightTurnedOff

Sends a signal when the light is turned off.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

The following is an example of script using the **Request Bus Interface**.

```
function example:OnActivate()
    LightComponentRequestBus.Event.TurnOnLight(self.entityId)
    LightComponentRequestBus.Event.TurnOffLight(self.entityId)
    LightComponentRequestBus.Event.ToggleLight(self.entityId)
end
```

## Component Reference

### Component Reference

The **Entity Inspector** is where you attach any of the components below to your entities.

**Note**
A handful of components arrive only by way of gems. The **Rain** component, for instance, requires that you turn on the Rain gem for your project first.
To dig deeper, see Add modular features and assets with Gems.

### AI
+ Behavior Tree
+ Navigation
+ Navigation Area
+ Navigation Seed

### Animation
+ Actor
+ AnimGraph
+ Anim Graph Net Sync
+ Attachment
+ Simple Motion

### Audio
+ Audio Area Environment
+ Audio Environment
+ Audio Listener
+ Audio Preload
+ Audio Proxy
+ Audio Rtpc
+ Audio Switch
+ Audio Trigger

### Camera
+ Camera
+ Camera Rig

### Editor
+ Comment

### Environment
+ Fog Volume
+ Infinite Ocean
+ Lightning
+ Lighting Arc
+ Rain
+ Sky Cloud
+ Sky Highlight
+ Snow
+ Water Volume

### Gameplay
+ Input
+ Random Timed Spawner
+ Simple State
+ Spawner
+ Tag

### Network
+ Network Binding

### PhysX

These components plug into the PhysX system, which the legacy physics system can't work alongside. You cannot mix and match components between the two systems.

For more details, see Simulating physics behavior with the PhysX system.
+ PhysX Ball Joint component
+ Cloth component
+ Blast Family component
+ Blast Family Mesh Data component
+ PhysX Character Controller
+ PhysX Collider
+ PhysX Fixed Joint component
+ PhysX Force Region
+ PhysX Hinge Joint component
+ PhysX Ragdoll
+ PhysX Rigid Body
+ PhysX Shape Collider
+ PhysX Terrain

### Physics (Legacy)

Components belonging to the legacy physics system won't operate with the PhysX system. See Physics in the *Amazon Lumberyard Legacy Reference* for more.

### Rendering
+ Area Light
+ Decal
+ Environment Probe
+ Geom Cache
+ High Quality Shadow
+ Lens Flare
+ Mesh
+ OccluderArea
+ Particle
+ Point Light
+ Portal
+ Projector Light
+ Render to Texture
+ VisArea

### Scripting
+ Lua Script
+ Script Canvas
+ Trigger Area

### Shape
+ Box Shape
+ Capsule Shape
+ Compound Shape
+ Cylinder Shape
+ Polygon Prism Shape
+ Sphere Shape
+ Spline
+ Tube Shape
+ White Box component
+ White Box Collider component

### Terrain
+ Legacy Terrain level component
+ River
+ Road

### UI
+ UI Canvas Asset Ref
+ UI Canvas Proxy Ref
+ UI Canvas on Mesh

### VR
+ VR Preview

### Miscellaneous
+ Transform

## See also

- [Lighting Arc](lighting-arc.md)
