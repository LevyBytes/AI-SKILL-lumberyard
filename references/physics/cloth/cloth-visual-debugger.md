# Cloth visual debugger: Cloth visual debugger

<a id="source-cloth-visual-debugger"></a> <a id="source-cloth-visual-debugger-1"></a>

This feature is in preview release and is subject to change.

Illustration: Debug visualization of the NVIDIA Cloth component ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-debugging.md)).

Switch on debug cloth visualization with the following console variables (CVARs) entered in the editor console.

**`cloth_DebugDraw <value>`**
Draw the cloth mesh wireframe.
**0**: Disable wireframe display.
**1**: Enable wireframe display.

**`cloth_DebugDrawNormals <value>`**
Draw the cloth mesh normals.
**0**: Disable normals display.
**1**: Enable normals display.
**2**: Enable normals, tangents and bitangents display.

**`cloth_DebugDrawColliders <value>`**
Draw the cloth colliders.
**0**: Disable collider display.
**1**: Enable collider display.

**`cloth_DebugDrawMotionConstraints <value>`**
Draw the cloth motion constraints.
**0**: Disable motion constraint display.
**1**: Enable motion constraint display.

**`cloth_DebugDrawBackstop <value>`**
Draw the cloth backstop.
**0**: Disable backstop display.
**1**: Enable backstop display.
