# Apply Effect Group At Position: Apply Effect Group At Position, Inputs, Outputs

<a id="source-apply-effect-group-at-position"></a> <a id="source-apply-effect-group-at-position-1"></a> <a id="source-inputs"></a> <a id="source-outputs"></a>

Places an effect group at a chosen point in the world. For effect group `xml` files that carry the **fadeDistance** parameter, this node is the one to use rather than the **[Enable Effect Group](enable-effect-group.md)** node.

How strong the effect appears scales with how near the camera sits to the given spot. Calling the node repeatedly lets you stamp the same effect group at several spots. Because the effect strength resets every frame, you have to fire the node on each frame.

See [Setting Effect Strength Based on Camera Distance](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/effect-groups-strength-camera-distance.md) for more.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/apply-effect-group-at-position-node.md#apply-effect-group-at-position-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/apply-effect-group-at-position-node.md#apply-effect-group-at-position-node-output)

Illustration: applyeffectgroupatposition, applyefffectgroupatpositionnode ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/apply-effect-group-at-position-node.md)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Fires the node. |
| Group Name | String | Path, relative, to the effect group xml file. |
| Position | Vector3 | The world spot at which the effect is placed. |

### Outputs

**Outputs**

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Fires once the effect begins. |
