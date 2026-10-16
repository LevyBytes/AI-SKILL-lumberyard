# Fur Shader: Fur Shader

<a id="source-fur-shader"></a> <a id="source-fur-shader-1"></a>

Lumberyard's **Fur** shader draws fur in real time. Apply it to any mesh and dial in its properties to shape how the fur looks and acts.

**Topics**
+ [Fur Combing](fur-combing.md)
+ [Fur Features](fur-features.md)
+ [Material Settings](material-settings.md)
+ [Fur Console Variables](fur-console-variables.md)
+ [Maya – Fur Previsualization](maya-fur-previsualization.md)
+ [3DSMax – Fur Previsualization](3dsmax-fur-previsualization.md)

To work with the fur shader, make a new material, pick **Fur** from the **Shader** drop-down, and apply that material to your mesh object.

Illustration: Creating a new fur shader material to apply to your mesh object. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur.md)).

Define where fur shows up, how it bunches, and how much strands vary across a mesh by setting a [Fur Heightmap](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-materialsettings.md). A fur heightmap is a grayscale texture like the one pictured below.

Illustration: Example fur heightmap texture. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur.md)).

Wherever a UV is brighter, the fur grows longer at that spot. Under **Shader Params**, change **Fur Length (cm)** to set the fur's length. The image below shows objects at various fur lengths.

Illustration: Example fur material shaders with varying fur lengths. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur.md)).
