# Fur Combing: Fur Combing

<a id="source-fur-combing"></a> <a id="source-fur-combing-1"></a>

Any mesh can take fur. That said, authoring meshes with fur in mind gives you a more deliberate result.

Illustration: Example of applying shader generation parameters to a mesh object. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-combing.md)).

For fur combing, turn on **Fur Color Data** under **Shader Generation Params**. Once it's on, the engine reads the mesh's vertex color to drive both the fur's direction and its length. The RGB channels map to an XYZ combing direction, while the alpha channel scales fur length.

Take a material whose vertex color is `1`, `0.5`, `0.5`, `0.25` (X, Y, Z, alpha) as an example. Those values comb the fur toward positive X. With alpha at `0.25`, the fur at that vertex grows to one fourth of whatever the material's **Fur Length (cm)** specifies.

For [Maya](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-previzmaya.md) and [3DSMax](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-previz3dsmax.md), Lumberyard ships shaders that make assigning vertex color data on your mesh easier.

To find out how to use these shaders, refer to the topics below:
+ [Maya – Fur Previsualization](maya-fur-previsualization.md)
+ [3DSMax – Fur Previsualization](3dsmax-fur-previsualization.md)
