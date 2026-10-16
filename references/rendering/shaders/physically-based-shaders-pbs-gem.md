# Physically Based Shaders \(PBS\) Gem

<a id="source-physically-based-shaders-pbs-gem-primitive-assets-gem-packaging-your-assets-white-box-gem-"></a> <a id="source-overview"></a> <a id="source-physically-based-shaders-pbs-gem"></a> <a id="source-physically-based-shaders-pbs-gem-1"></a>

What the Physically Based Shader (PBS) Reference Gem amounts to is a tidy set of 32 sample materials ready to drop onto a **[Mesh](../mesh.md)** component. Built on the [Illum Shader](illum-shader/shader-parameters.md), they span a broad spread of surface types — from matte through shiny, metallic, and reflective. For more information about rendering physically based materials, see [Shader Rendering System](shader-rendering-system.md).

New projects switch the PBS Reference Gem on by default, as does the default **Samples Project**. Previewing, editing, and applying a material to a mesh all happen in the **Material Editor**.

The walkthrough below sketches a very basic flow for putting a PBS Reference Gem material on an object. It assumes your project is **Samples Project**, Lumberyard's default.

**To apply materials contained in PBS Reference Gem**

1. Open a level in Lumberyard.

1. [Create a new entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md).

1. [Add](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-working-adding.md) a [Mesh](../mesh.md) component to your entity.

1. Over in the [**Entity Inspector**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-inspector.md), find the **Mesh** component and, by the **Mesh Asset** property, choose '**…**' to point at an asset.

When the **Pick Static Mesh** dialog opens, navigate to `\SamplesProject\Objects\Primitives`, choose any of the `.cgf` files there, and choose **OK**.
Illustration: The file cylinder_001.cgf is selected in the Pick Static Mesh dialog ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-pbs.md)).

Whatever object you chose shows up in your **Viewport**.
Illustration: The cylinder appears in the Viewport ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-pbs.md)).

1. Check that your object is still selected.

Bring up the Material Editor by pressing **M** or by going to **Tools**, **Material Editor**.

1. In the navigation pane of the **Material Editor**, navigate to `\Gems\PBSreferenceMaterials\Assets\materials\pbs_reference`.

Choose one of the `.mtl` files shown.
Illustration: The file car_paint.mtl is selected in the Material Editor ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-pbs.md)).

1. On the **Material Editor**'s toolbar, choose the **Assign Item to Selected Object** icon.
Illustration: Click the Assign Item to Selected Objects icon in the toolbar ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-pbs.md)).

Move or close the **Material Editor** so your **Viewport** is in view.

The material you assigned now sits on your object.
Illustration: The assigned material is applied to the cylinder in the Viewport ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-pbs.md)).
