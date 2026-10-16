# Cloth simulation constraints: Cloth simulation constraints, Motion constraints, Backstop

<a id="source-cloth-simulation-constraints"></a> <a id="source-cloth-simulation-constraints-1"></a> <a id="source-motion-constraints"></a> <a id="source-backstop"></a>

This feature is in preview release and is subject to change.

Constraints cap how far cloth particles may move, which holds back mesh penetration and yields steadier cloth simulation results. Two constraint types exist in Amazon Lumberyard: **Motion constraints** and **Backstop**.

**Motion constraints** - Hold a simulated cloth particle inside a sphere-shaped region. That sphere sits relative to the matching unsimulated vertex position.

**Backstop** - Keep a simulated cloth particle out of a sphere-shaped region. That sphere sits relative to the matching unsimulated vertex position.

You set Motion constraints and Backstop properties by authoring vertex color streams for the mesh in a content tool such as Maya. At export time through **FBX Settings**, you choose which vertex color streams and color channels feed those properties in the **Cloth** modifier.

Both Motion constraints and Backstop properties act per vertex and work with **Actor** and **Mesh** components alike.

### Motion constraints

Motion constraints confine a simulated cloth particle to a sphere-shaped region centered on the matching vertex of the unsimulated mesh. The sphere's radius comes from the Motion Constraints value in the vertex color stream together with the **Max Distance**, **Scale** and **Bias** properties found in the **Motion constraints** group of the **Cloth** component.

When there is no vertex color stream, each vertex's Motion constraints default to **1.0**. Motion Constraints stream values run from **0.0** through **1.0**. A stream value of **0.0** pins the simulated particle exactly to its unsimulated mesh vertex.

The diagram below visualizes Motion constraints.

Illustration: Motion constraint diagram for cloth simulation ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-constraints.md)).

### Backstop

Cloth colliders are just simple primitives, so there are cases where they cannot keep simulated cloth particles from poking through other meshes. **Backstop** lets you fine-tune particle behavior to handle exactly those cases.

Backstop keeps a simulated cloth particle out of a sphere-shaped region. The sphere is placed along the normal of the matching unsimulated mesh vertex via an offset property. Defining it needs color channels from a vertex color stream for both the sphere radius and its offset. The **Backstop Radius** and **Backstop Offset** values in the vertex color stream get scaled by the **Radius** and **Offset** values in the **Cloth** component **Backstop** properties.

Since any vertex color channel holds only values from **0.0** to **1.0**, the channel value standing for the **Backstop Offset** property is remapped onto a range from **-1.0** to **1.0**.

When the Backstop Offset vertex color value is **1.0**, it is scaled by the **Back Offset** property of the **Cloth** component, putting the backstop sphere behind the unsimulated mesh vertex.

When the Backstop Offset vertex color value is **0.0**, it remaps to **-1.0** and is scaled by the **Front Offset** property of the **Cloth** component, putting the backstop sphere in front of the unsimulated mesh vertex.

When the Backstop Offset vertex color value is **0.5**, it remaps to **0.0** and is scaled by the **Back Offset** property of the **Cloth** component, putting the backstop sphere right on the matching unsimulated vertex.

The Backstop Radius vertex color channel ranges from **0.0** to **1.0**. Setting **0.0** in that channel switches off the backstop for that vertex.

The diagram below visualizes Backstop.

Illustration: Backstop diagram for cloth simulation ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-constraints.md)).
