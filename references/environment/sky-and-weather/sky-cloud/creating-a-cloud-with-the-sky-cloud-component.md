# Sky Cloud: Sky Cloud, Working With Slices, Overview, Sky Cloud, Creating a Cloud with the Sky Cloud Component

<a id="source-sky-cloud-working-with-slices"></a> <a id="source-overview"></a> <a id="source-sky-cloud"></a> <a id="source-sky-cloud-1"></a> <a id="source-creating-a-cloud-with-the-sky-cloud-component"></a>

****

| --- |
| This is a [preview] feature whose behavior may still change. |

The **Sky Cloud** component builds detailed, realistic cloud effects across your game levels. Before you can use it, the [**Sky Clouds**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-cloud.md) gem has to be enabled in your project. For more information, see [Add modular features and assets with Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md).

For details on cloud shading settings, distance clouds, and cloud shadows, see [Adding Clouds](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/weather-clouds-intro.md).

**Note**
[Legacy clouds] are superseded by the **Sky Cloud** component.

**Example Sky Cloud Component**

Illustration: Example Sky Cloud component in Lumberyard. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md)).

Lumberyard offers two ways to render clouds:

**Common clouds**
A sprite-based path that keeps shading simple to stay fast. Up close these clouds look 3D, but past a configurable distance from the viewer an [imposter](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ly-glos-chap.md#imposter) takes their place.

**Volumetric clouds**
A path that applies advanced shading for realistic [voxelized](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ly-glos-chap.md#voxel) 3D clouds, at the cost of slower rendering.

The **Sky Cloud** component lets you do the following:
+ Randomly generate common and volumetric clouds in controlled areas.
+ Control where clouds generate by using entities with **[Box Shape](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-shapes.md)** components.
+ Define the area in which clouds can move with a loop box.
+ Programmatically manage **Sky Cloud** component properties with the **Script Canvas** editor, Lua scripting, and the **Track Editor**.
+ Create and use slices that include cloud components.

The procedure below walks through making a common or volumetric cloud with the **Sky Cloud** component. Once a cloud exists, the procedures in this chapter let you tailor its look and motion.

**Topics**
+ [Creating a Cloud with the Sky Cloud Component](creating-a-cloud-with-the-sky-cloud-component.md)
+ [Sky Cloud Component Properties](component-properties.md)
+ [Creating a Loop Box](creating-a-loop-box.md)
+ [Setting Fade Distance](creating-a-loop-box.md)
+ [Changing the Cloud Display](creating-a-loop-box.md)
+ [Setting Up Cloud Generation Areas](setting-up-cloud-generation-areas.md)

### Creating a Cloud with the Sky Cloud Component

**To create a cloud**

1. [Create an entity.](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md)

1. From the **Entity Outliner**, choose the new entity, then in the **Entity Inspector** click **Add Component** followed by the **Sky Cloud** component.
Illustration: Under Environment, select the Sky Cloud component. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md)).

1. Click **Add Required Component** so the **[Box Shape](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-shapes.md)** component is added.
Illustration: Click Add Required Component to add the Box Shape component ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md)).

1. In the **Entity Inspector**, scroll to the bottom of the **Sky Cloud** component properties and click **Generate**. Doing so creates a common cloud rendered with sprite-based shading in the viewport.
Illustration: At the bottom of the Sky Cloud component box, click Generate to create a cloud in the viewport. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md)).

1. To convert that common cloud into a volumetric one, enable the [**Volumetric Rendering**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md#component-sky-cloud-properties-volumetric) property.
Illustration: Under Volumetric Rendering, select Enabled to create a volumetric cloud. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-sky-cloud.md)).
