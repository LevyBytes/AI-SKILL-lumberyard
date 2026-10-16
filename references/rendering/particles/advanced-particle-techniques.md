# Advanced Particle Techniques

<a id="source-advanced-particle-techniques"></a> <a id="source-advanced-particle-techniques-1"></a> <a id="source-emitting-particles-from-geometry"></a> <a id="source-creating-exploding-geometry-particle-effect"></a> <a id="source-attaching-particles-to-character-animations-for-previewing"></a> <a id="source-generating-particles-from-surface-properties"></a>

The tools and features covered here are legacy. To make legacy tools available again inside Lumberyard Editor, switch off the CryEntity Removal gem — either from the Project Configurator or via the command line. The Lumberyard Legacy Reference goes deeper on legacy features.

Reach for the following advanced Particle Editor techniques to spawn particles off geometry, build an effect that explodes, preview effects on an animated character, or drive particles from surface properties.

### Emitting Particles from Geometry

Follow these steps to spawn particles from the parent geometry.

**To emit particles from geometry**

1. Build a parent emitter whose `.cgf` mesh asset is set in the **Geometry** input under **Particles**. For more information, see [Creating and Managing Particle Emitters](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/particle-emitter-creating.md).

1. Add a second emitter as a child of that first one.

1. On the child emitter, within its emitter attributes, set **Spawn Indirection** to **Parent Start**.

1. Set **AttachType** to **Render** and **AttachForm** to **Vertices**.

Now the child's particles emit from its parent's mesh.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/particle-advanced.md)

**Note**
Pick whichever **Attach Type** and **AttachForm** give you the effect you're after.

### Creating Exploding Geometry Particle Effect

Follow these steps to make an effect that instantly bursts into flying chunks.

**To create an exploding geometry particle effect**

1. Make an emitter. In the **Attributes** panel, under **Particles**, set a multipart `.cgf` file on the **Geometry** input.

1. Set **Geometry** in **Pieces** to whichever fits your case: **RandomPieces** or **AllPieces**.

1. Dial in suitable values for **Gravity**, **Speed**, **Rotation Rate**, and others to sell the explosion.

1. Optionally set **Collision** parameters so the pieces are physicalized.

### Attaching Particles to Character Animations for Previewing

Follow these steps to preview your effects on an animated character within your level.

**To attach a particle to an animation**

1. Within Lumberyard Editor, choose **Tools**, **Asset Browser**.

1. From the **Asset Browser**, drag a `.cdf` character asset that carries animations into the Lumberyard Editor viewport, then close the **Asset Browser**.

1. Within the **Entity Inspector**, click **Add Component** and, under **Animation**, select **Simple Animation**.

1. Under **Simple Animation**, use the **+** button to drop in an element, then choose which animation it plays.

1. Open the **Particle Editor** and drag whichever effect you'd like to preview into your level.

1. Back in the **Entity Inspector**, click **Add Component**, then under **Animation** pick **Attachment**.

1. Under **Attachment**, click the target entity picker and choose your character in the viewport.

1. From the joint list, choose a joint name to bind the effect to, and set an offset if needed.

1. From the bottom toolbar, click **AI/Physics** — or hit **Ctrl+G** — so the animation runs and you can preview the effect.

### Generating Particles from Surface Properties

An object's material surface properties let you define the event-driven effects that fire when the object undergoes some event. Such events can be declared either on a render material or on specific pieces and surfaces within a `.cgf` asset.

Many of those properties pin down which particle effects fire on events such as a footstep or a bullet strike. For the effect that should spawn as a geometry piece snaps off an object, fill in these parameters within a Lua script:

**Name**
Names the particle effect to use.

**Scale**
Scales the particle's size up or down.

**Count_scale**
Scales the particle counts up or down.
