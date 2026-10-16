# Working with camera screen effects: Working with camera screen effects, Depth of Field, Motion Blur

<a id="source-working-with-camera-screen-effects"></a> <a id="source-working-with-camera-screen-effects-1"></a> <a id="source-depth-of-field"></a> <a id="source-motion-blur"></a>

Rendering cameras let you set up custom viewpoints inside a level. You can fire them off through the Track View or via the **Enable Depth Of Field** Script Canvas node. They see heavy use in animated sequences.

To learn how to add and work with rendering cameras, see [Camera Entity].

### Depth of Field

For depth of field (DOF), Lumberyard relies on an efficient gather-based implementation. DOF adds realism to a scene by mimicking how an actual camera behaves. A broad depth of field keeps all or nearly all of the scene in focus, while a narrow one holds focus only on objects within a set distance of the camera.

Illustration: Depth of Field ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-cameras.md)).

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-cameras.md)

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-cameras.md)

Switch depth of field on through the `r_depthOfFieldMode` console variable. For controlling it, turn to the Track View or the **Enable Depth Of Field** Script Canvas node.

### Motion Blur

Lumberyard's motion blur is a sample-weighted implementation, and its settings parallel the shutter speed controls of a real camera.
