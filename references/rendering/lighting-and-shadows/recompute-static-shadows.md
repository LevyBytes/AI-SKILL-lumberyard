# Recompute Static Shadows: Recompute Static Shadows, Inputs, Outputs

<a id="source-recompute-static-shadows"></a> <a id="source-recompute-static-shadows-1"></a> <a id="source-inputs"></a> <a id="source-outputs"></a>

Forces the cached shadow maps to be recalculated.

**Contents**
+ [Inputs](recompute-static-shadows.md#source-inputs)
+ [Outputs](recompute-static-shadows.md#source-outputs)

Illustration: recompute static shadows, recomputestaticshadows ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/recompute-static-shadows-node.md)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Bounds | AABB | Specifies the area where shadow maps should be recomputed. |
| Next Cascade Scale | Number | Multiplier for scaling the bounding boxes for subsequent cached cascades. The bounding boxes are scaled versions of the preceding cascades. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
