# Using the Particle Editor: Using the Particle Editor, Adding a Particle Component

<a id="source-using-the-particle-editor"></a> <a id="source-using-the-particle-editor-1"></a> <a id="source-adding-a-particle-component"></a>

The tools and features covered here are legacy. To make legacy tools available again inside Lumberyard Editor, switch off the CryEntity Removal gem — either from the Project Configurator or via the command line. The Lumberyard Legacy Reference goes deeper on legacy features.

Turn to the **Particle Editor** to create, edit, preview, and save the particle libraries and emitters used by entities throughout your levels.

**To open the Particle Editor**
+ Within Lumberyard Editor, choose **Tools**, **Particle Editor**. The particle editor icon on the Lumberyard Editor toolbar works too.

Illustration: Particle Editor interface ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/particle-editor.md)).

These UI elements make up the **Particle Editor**:
+ **Libraries** panel – Lists the particle art assets. Several libraries can be viewed and worked with at the same time.
+ **Preview** panel – Shows the active, selected particle effect. Its camera moves on its own to frame the whole particle. Pan, zoom, and rotate that camera using the **W**, **A**, **S**, and **D** keys plus the mouse.
+ **Attributes** panel – Shows the property set belonging to whichever particle is selected.
+ **Level of Detail** panel – Shows level of detail (LOD) data for the particles you've added. For more information, see [Managing Particle Level of Detail (LOD)](managing-particle-level-of-detail-lod.md).

### Adding a Particle Component

**To add a particle component to your level**
+ Do one of these:
  + Pull a particle emitter out of the **Particle Editor** library and let it drop onto the **Lumberyard Editor** viewport.
  + Pull a particle effect asset out of the **Asset Browser** into your scene, then choose the emitter you'd like from the **Entity Inspector** properties. For more information, see [Entity Inspector](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-inspector.md).
  + Create a **Particle** component entity and point its **Particle effect library** parameter at the effect. For more information, see the **[Particle](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-particle.md)** component and [Adding Components to an Entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-working-adding.md).
