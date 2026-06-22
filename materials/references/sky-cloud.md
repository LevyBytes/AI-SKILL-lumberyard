# Sky Cloud, Working With Slices

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Sky Cloud; Working with Slices.

## Sky Cloud

### Sky Cloud

****

| --- |
| This is a [preview] feature whose behavior may still change. |

The **Sky Cloud** component builds detailed, realistic cloud effects across your game levels. Before you can use it, the [**Sky Clouds**](gems-system-gem-cloud.md) gem has to be enabled in your project. For more information, see [Add modular features and assets with Gems](gems-system-gems.md).

For details on cloud shading settings, distance clouds, and cloud shadows, see [Adding Clouds](weather-clouds-intro.md).

**Note**
[Legacy clouds] are superseded by the **Sky Cloud** component.

**Example Sky Cloud Component**

![[Example Sky Cloud component in Lumberyard.]]

Lumberyard offers two ways to render clouds:

**Common clouds**
A sprite-based path that keeps shading simple to stay fast. Up close these clouds look 3D, but past a configurable distance from the viewer an [imposter](ly-glos-chap.md#imposter) takes their place.

**Volumetric clouds**
A path that applies advanced shading for realistic [voxelized](ly-glos-chap.md#voxel) 3D clouds, at the cost of slower rendering.

The **Sky Cloud** component lets you do the following:
+ Randomly generate common and volumetric clouds in controlled areas.
+ Control where clouds generate by using entities with **[Box Shape](component-shapes.md)** components.
+ Define the area in which clouds can move with a loop box.
+ Programmatically manage **Sky Cloud** component properties with the **Script Canvas** editor, Lua scripting, and the **Track Editor**.
+ Create and use slices that include cloud components.

The procedure below walks through making a common or volumetric cloud with the **Sky Cloud** component. Once a cloud exists, the procedures in this chapter let you tailor its look and motion.

**Topics**
+ [Creating a Cloud with the Sky Cloud Component](#creating-a-cloud-with-the-sky-cloud-component)
+ [Sky Cloud Component Properties](#component-sky-cloud-properties)
+ [Creating a Loop Box](#component-sky-cloud-loop-box)
+ [Setting Fade Distance](#component-sky-cloud-fade-distance)
+ [Changing the Cloud Display](#component-sky-cloud-display)
+ [Setting Up Cloud Generation Areas](#component-sky-cloud-generation-area)

### Creating a Cloud with the Sky Cloud Component

**To create a cloud**

1. [Create an entity.](creating-entity.md)

1. From the **Entity Outliner**, choose the new entity, then in the **Entity Inspector** click **Add Component** followed by the **Sky Cloud** component.
![[Under Environment, select the Sky Cloud component.]]

1. Click **Add Required Component** so the **[Box Shape](component-shapes.md)** component is added.
![[Click Add Required Component to add the Box Shape component]]

1. In the **Entity Inspector**, scroll to the bottom of the **Sky Cloud** component properties and click **Generate**. Doing so creates a common cloud rendered with sprite-based shading in the viewport.
![[At the bottom of the Sky Cloud component box, click Generate to create a cloud in the viewport.]]

1. To convert that common cloud into a volumetric one, enable the [**Volumetric Rendering**](#component-sky-cloud-properties-volumetric) property.
![[Under Volumetric Rendering, select Enabled to create a volumetric cloud.]]

### Sky Cloud Component Properties

![[Sky Cloud component properties in Lumberyard Editor.]]

The **Sky Cloud** component's properties fall into the categories below. See each section for the detailed parameter descriptions.

**Cloud material**
Assigns the material for [common cloud rendering](shader-ref-common-cloud.md). By default this is `baseclouds.mtl`. Click (**…**) to choose another material built on the common cloud shader.

**[Volumetric Rendering](#component-sky-cloud-properties-volumetric)**
Turns on [volumetric cloud rendering](shader-ref-volumeobject.md) and sets the cloud's material and density.

**[Movement](#component-sky-cloud-properties-movement)**
Sets how the clouds drift over time.

**[Display](#component-sky-cloud-properties-display)**
Sets which visual aids appear while you view the cloud in Lumberyard Editor.

**[Generation](#component-sky-cloud-properties-generation)**
Sets the parameters used to generate clouds when you click **Generate**.

### Volumetric Rendering Parameters

Turning on **Volumetric Rendering** produces a realistic-looking volumetric cloud that is [voxelized](ly-glos-chap.md#voxel) and rendered with the [Volume Object shader](shader-ref-volumeobject.md).

Leaving **Volumetric Rendering** off produces a sprite-based common cloud that uses the [Common Cloud shader](shader-ref-common-cloud.md).

| Name | Description |
| --- | --- |
| Enabled | When selected, the cloud renders volumetrically. When cleared, the common cloud shader is used instead. |
| Volume material | The [Volume Object](shader-ref-volumeobject.md) based material used to render volumetric clouds. This parameter requires Volumetric rendering to be on. By default it is volumeClouds.mtl. |
| Density | Sets the volumetric cloud's density. This parameter requires Volumetric rendering to be on. |

### Movement Parameters

The **Movement** parameters control how the cloud travels inside its [loop box](#component-sky-cloud-loop-box).

| Name | Description |
| --- | --- |
| AutoMove | When selected, the cloud drifts by itself. |
| Velocity | The speed in meters per second and the cloud's motion across the X, Y, and Z axes. |
| FadeDistance | The distance in meters from the loop box edge that marks where the cloud starts fading out before it wraps to the opposite side. |

### Display Parameters

Turn on the **Display** parameters to make the cloud easier to picture while editing.

| Name | Description |
| --- | --- |
| Display Spheres | Shows a sphere for every particle. Turn this on to picture the cloud's full volume. |
| Display Volumes | Shows the box for each volume making up the cloud. Turn this on to see the cloud's general shape. For more information, see [Setting Up Cloud Generation Areas](#component-sky-cloud-generation-area). |
| Display Bounds | Shows the bounds of the whole cloud, particles included. Turn this on to help you position clouds. |

### Generation Parameters

The **Generation** parameters set the variables used to build clouds procedurally.

| Name | Description |
| --- | --- |
| Rows | How many rows the cloud texture has. Leave this at 4 when the default cloud material or volume material is in use. |
| Seed | The seed for the random number generator. A given seed produces the same clouds no matter where it's applied. |
| Columns | How many columns the cloud texture has. Leave this at 4 when the default cloud material or volume material is in use. |
| Sprites | How many sprites get generated. |
| Render Row | Which row of the cloud texture is set aside for rendering. |
| Scale | The base scale of the cloud's sprites. |
| Size Variation | The random size spread among the sprites within the cloud. |
| Min Distance | The minimum spacing between the generated sprites inside the cloud. |
| Fill By Volume | Fills the boxes on the child entities according to volume. |
| Fill By Loopbox | Fills the loop box volume rather than the box volumes on the child entities. |
| Generate | Builds a cloud from the current generation variables. |

### Creating a Loop Box

Adding a **Sky Cloud** component to an entity also brings along a **Box Shape** component that serves as the loop box. That loop box marks the limits within which the cloud can travel. As soon as the cloud hits one side of the loop box, it snaps to the opposite side so its motion keeps looping.

**To set up the loop box**

1. From the **Entity Outliner**, select the entity carrying the **Sky Cloud** component.

1. In the **Entity Inspector**, edit the **[Box Shape](#adding-loop-box)** component. Set its **Dimensions** values to the loop box size you want.

As an example, **X** = **500.00** m, **Y** = **500.00** m, **Z** = **200.00** m.
![[Modify the Box Shape component's Dimension property to specify the size of the cloud's loop box]]

1. To watch the cloud move inside the loop box, enable **AutoMove** in the **Sky Cloud** component properties.
![[In the Sky Cloud component's properties, under Movement, select AutoMove to enable cloud movement.]]

### Setting Fade Distance

**Fade Distance** sets where the cloud starts fading as it nears the loop box edge. That keeps the cloud from popping in and out at the box's edges.

Smaller values make the cloud fade only right at the loop box edge. Larger values start the fade nearer the loop box center.

**Example**
The images below show two clouds.
Cloud (1) sits near the loop box edge yet still looks solid thanks to a small fade value. Cloud (2) sits just as close to the edge but looks faded because of a larger fade value.

![[Example Setting Fade Distance parameter for the Sky Cloud component to make clouds fade as they closer to the loop box.]]

**To set the fade distance**

1.  From the **Entity Outliner**, select the entity carrying the **Sky Cloud** component.

1. In the **Entity Inspector**, within the **Sky Cloud** component properties, move the **FadeDistance** slider or type a value into the **FadeDistance** box.
**Note**
This value, in meters, shouldn't go beyond half the loop box's length along the axis the cloud is traveling.

### Changing the Cloud Display

The **Display** parameters on the **Sky Cloud** component alter how the cloud appears in the viewport. Use them to visualize different aspects of the cloud.

![[The Sky Cloud component's available Display parameters include Display Spheres, Display Volumes, and Display Bounds.]]

With **Display Spheres** selected, the viewport draws a sphere for each cloud particle.

**To display the cloud as spheres**

1. From the **Entity Outliner**, select the entity carrying the **Sky Cloud** component.

1. In the **Entity Inspector**, within the **Sky Cloud** component properties, select **Display Spheres**.
**Example**
![[Example Sky Cloud component with the Display Spheres parameter which displays a sphere for each cloud particle.]]

With **Display Volumes** selected, the viewport draws the boxes that form each part of the cloud volume. For more information, see [Setting Up Cloud Generation Areas](#component-sky-cloud-generation-area).

**To display the cloud as volumes**

1. From the **Entity Outliner**, select the entity carrying the **Sky Cloud** component.

1. In the **Entity Inspector**, within the **Sky Cloud** component properties, select **Display Volumes**.
**Example**
![[Example Sky Cloud component with the Display Volumes which displays the box for each volume that is part of the cloud.]]

With **Display Bounds** selected, the viewport draws a box covering every area of the cloud.

**To display the cloud's bounds**

1. From the **Entity Outliner**, select the entity carrying the **Sky Cloud** component.

1. In the **Entity Inspector**, within the **Sky Cloud** component properties, select **Display Bounds**.
**Example**
![[Example Sky Cloud component with the Display Bounds which displays a box that contains all areas of the cloud.]]

### Setting Up Cloud Generation Areas

Cloud generation areas let you shape your cloud however you like. To mark out these areas, attach **Box Shape** components to child entities beneath the main parent entity.

![[Create child entities and add Box Shape components to define the size and shape of the cloud.]]

**To define cloud generation areas**

1. [Create an entity](creating-entity.md) and give it a descriptive name, for example **CloudGenerator**.

This becomes the parent entity for your cloud generation areas.

1. Attach the **Sky Cloud** and **Box Shape** components to the entity.

1. In the **Entity Inspector**, for the **Sky Cloud** component, clear the **Fill by Loopbox** check box.

Clearing it makes the clouds render within the child entities instead of inside the current entity's box shape.
![[Clear the Fill By Loopbox option.]]

1. Create one more entity with a descriptive name, for example **CloudVolume1**, and then attach the **Box Shape** component.

1. Adjust the dimensions and position of that **Box Shape** component to fit a cloud you want to build.

1. Run through the previous two steps again, adding more entities until your clouds are laid out the way you want.
![[Position the box shapes to form the cloud's shape and volume]]

1. To parent every entity to the **CloudGenerator** entity, select them all and drag them onto the parent entity.
![[Parent the CloudVolume entities by selecting and dragging them to the CloudGenerator entity.]]

1. Select the parent entity, and in the **Entity Inspector**, for the **Sky Cloud** component, click **Generate**.
![[Click Generate to create the clouds.]]

## Working with Slices

### Working with Slices

Think of a slice as a bundle of configured [entities](component-intro.md) saved together as one reusable asset. They give you an easy way to package entities, along with other slices, so the whole grouping can be reused. While they resemble [prefabs], slices belong to the newer component entity system. One key difference: a slice may hold component entities, which prefabs are not able to do. Slices also support full cascading nesting, something prefabs lack. To illustrate: an entire world, plus a car, a house, and a level within it, are each slices, every one of them cascading down from a set of other slices.

From any group of entities you have positioned and set up, you can produce a single slice asset, no matter how many entities are involved. The relationships among those entities are unrestricted. They might, for instance, sit in a parent/child transform hierarchy, though that arrangement is optional.

Other slices can live inside a slice as instances. Whenever you alter a slice instance that sits within another slice, those edits are recorded on the instance as overrides, expressed as a data differential or delta. Such recorded edits can include adding entities, removing entities, or changing component property values.

While assembling a level, you end up dropping the same item over and over again — a prop, some furniture, or a bit of landscaping. One way to get multiple copies of an item is to copy and paste it across the level. Go that route and each copy ends up with its own separate properties. Then, to alter a single property — say, recoloring every motorbike from red to blue — you would be forced to edit each copy one at a time. That approach wastes effort and is slow.

Slices in Lumberyard let you adjust just one copy of an item and then propagate that edit to every other copy of it across the game project. That propagation does not happen on its own, however. So it is entirely possible to tweak a slice instance and leave the change unsaved, which keeps that one instance distinct. A slice instance can also be detached so it stops inheriting any saved edits; once detached, it turns into an ordinary entity carrying its own properties.

A slice carries entities — their components and properties included — and can additionally hold instances of other slices. Being able to nest slices while keeping the hierarchy intact, rather than flattening it, is something only Lumberyard offers.

Within your game project directory, slices are written out as `.slice` files.

**Example**
Inside the **Entity Outliner**, the icon and color of each entity let you tell them apart.

![[Slices in the Entity Outliner.]]

****

| Icon | Description |
| --- | --- |
| ![[Image NOT FOUND]] | White entities stand on their own. No slice instance includes them. |
| ![[Image NOT FOUND]] | Blue entities belong to a slice instance. |
| ![[Image NOT FOUND]] | When entities are joined by lines, that marks a parent-and-child hierarchy. Here, both the parent and child entities sit inside a slice instance. |
| ![[Image NOT FOUND]] | Orange entities carry overrides — that is, their component property values differ from the source slice. |
| ![[Image NOT FOUND]] | A dot beside a parent entity signals that one of its child entities holds an override. Here, the **DoorWay_Parent** entity has three children, each of which carries overrides. |
| ![[Image NOT FOUND]] | Shaded entities mark the slice roots. Here, the **TimerParent** entity together with its grandchildren are slice roots. |

**Topics**
+ [Anatomy of a Slice](dynamic-slices-overview-anatomy.md)
+ [Creating a Slice](component-slices-creating.md)
+ [Instantiating a Slice](component-instantiating-slice.md)
+ [Creating Nested Slices](component-inheriting-slice.md)
+ [Modifying a Slice and Saving Changes](component-slice-push-changes.md)
+ [Detaching Entities and Slice Instances](component-slice-detaching.md)
+ [Reverting and Forcing Overrides](component-slice-override.md)
+ [Slice Reloading](component-slice-reloading.md)
+ [Working with Dynamic Slices](dynamic-slices-what-is.md)
+ [Slice Favorites](component-slice-favorites.md)
+ [Converting Slices with the Slice Upgrade Pipeline](component-slice-upgrade-process.md)

Throughout this chapter, the following vocabulary is used when describing how to work with slices.

**Source Slice**
When you create a slice, the `.slice` asset that gets written into the game project directory is the source slice.

**Owning Slice**
The entities of a slice instance trace back to an owning slice. Take a tire entity from an instance of `wheel.slice`; that entity is owned by `wheel.slice`. A slice pushes its changes down automatically to every slice instance entity under its ownership. Suppose you revise the material reference on a tire entity owned by a `wheel.slice` instance. Pushing that revision back to the source `wheel.slice` makes Lumberyard refresh all the other tire entities belonging to `wheel.slice`.
A given entity may belong to several owning slices. Extending the example, `motorcycle.slice` contains two instances of `wheel.slice`. The tire entity inside those two `wheel.slice` instances, sitting within `motorcycle.slice`, draws inheritance from both the wheel slice and the motorcycle slice.

**Slice Instance**
Each separate instantiation of a source slice is a slice instance. It picks up its entities and properties from the source slice (the `.slice` file) and refreshes whenever that source slice changes.
A single slice instance is yours to edit. Pushing those edits to the source slice asset is what spreads them to every instance of that source slice.
Edits you make to one slice instance stay confined to it until you push them upward to the source slice.

**Slice Entity**
Entities a slice owns go by the name slice entities, and each one inherits from its source slice. By color, the **Entity Outliner** separates slice entities from those that are not — blue marks slice entities, while white marks non-slice entities.

**Saving Slice Overrides**
To save slice overrides is to commit an instance's entity edits back to a source slice. Invoking the **Save slice overrides** command causes Lumberyard to ask which edits or overrides you would like saved. With a nested slice, you additionally pick which slice along the hierarchy will take the overrides.
Once overrides are saved, Lumberyard refreshes every instance of that slice on its own. Any of those instances holding unsaved overrides or edits will not take in the updates to those overrides. Resyncing a slice's entities and properties back to the source slice is done by reverting them.
See [Modifying a Slice and Saving Changes](component-slice-push-changes.md) for further detail.
The **Translate** value of the **Transform** component is one thing Lumberyard does not write to the slice. Because that value fixes an entity's spot in the level, it is held back from influencing other slice instances.

**Overriding**
Altering any portion of a slice — whether you add a component or change a property — produces an override or modification, which is what makes the slice instance diverge from its source slice. To set them apart from unchanged properties, overridden component properties show up in a bold orange font within the **Entity Inspector**.
Save those overrides and they propagate to every slice instance, at which point they cease being overrides and the font reverts to normal. Overrides you leave unsaved persist for that one instance even as other changes arrive from the source slice.
You can also force an override onto a property you have yet to touch, and you can revert overrides on an entity, a component, or a property.
See [Reverting and Forcing Overrides](component-slice-override.md) for further detail.

**Detaching**
An entity inside a slice can be detached, which pulls it out of that slice instance so it stops getting updates whenever changes are saved to the source slice.
Any slice instance can likewise be detached, after which it receives none of the changes saved to the slice.
See [Detaching Entities and Slice Instances](component-slice-detaching.md) for further detail.

**Nesting**
Saying a slice instance is nested simply means it sits as a child beneath another slice instance.
Push a nested slice instance up to its parent's source slice and that nested instance then inherits both from its own original source slice and from whichever source slices own its parents.
A nested slice instance and its parent share one transform hierarchy. See **Transform Hierarchy** for further detail.

**Inheriting**
Across their hierarchy, slice instances pull data from every source slice. Where a slice instance inherits from more than one source slice, inheritance is prioritized top to bottom following the outliner hierarchy.
Inheritance can be lost by a slice instance. Edit a slice instance and then skip saving those edits to the source slice, and that instance forfeits its inheritance. Restoring it requires either resetting the slice instance or saving the changes.

**Transform Hierarchy**
How entities move, rotate, and scale — both in the editor and at run time — is governed by a transform hierarchy. A child entity takes on its parent's transform data, so moving, rotating, or scaling a parent always carries its children along. That said, a child can still be moved, rotated, and scaled on its own, apart from its parent.

**Slice Hierarchy**
A slice instance's relationship to its source slices is laid out by a slice hierarchy. An entity nested inside a slice may potentially draw inheritance from several source slices. Should that occur, slice data higher in the slice hierarchy wins out over slice data lower in it.

**Data Patch**
In general terms, a data patch records the difference between two serializable objects, so that applying the patch to the first object yields the second. For slices specifically, editing a slice instance in the Editor to create an override generates a data patch, which is then written to a slice file. The data patch stored within a slice retains everything needed to take the source slice and reproduce a slice carrying overrides. That could be as minor as changing one field's value, or as involved as adding or removing components or whole entities.
