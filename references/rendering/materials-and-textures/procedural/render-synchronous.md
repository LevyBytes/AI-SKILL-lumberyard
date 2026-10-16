# Render Synchronous: Render Synchronous, Inputs, Outputs

<a id="source-render-synchronous"></a> <a id="source-render-synchronous-1"></a> <a id="source-inputs"></a> <a id="source-outputs"></a>

Rebuilds the texture maps for every procedural material carrying pending parameter changes. Because that work runs synchronously, the textures are ready by the moment the node finishes. As a rule, pick this node where frame rate isn't a worry and you'd rather skip the added complexity of the **[Render Asynchronous](render-asynchronous.md)** node.

**Note**
Should the **Set Input &lt;Type&gt;** nodes leave a procedural material untouched — meaning it has no pending parameter changes — the **Render Synchronous** node passes over that material.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/render-synchronous-node.md#render-synchronous-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/render-synchronous-node.md#render-synchronous-node-output)

Illustration: RenderSynchronousNode generates the texture map for all materials with parameter changes. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/render-synchronous-node.md)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
