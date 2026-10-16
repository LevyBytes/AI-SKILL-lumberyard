# Render Asynchronous: Render Asynchronous, Inputs, Outputs

<a id="source-render-asynchronous"></a> <a id="source-render-asynchronous-1"></a> <a id="source-inputs"></a> <a id="source-outputs"></a>

Queues up every procedural material with outstanding parameter changes so each can regenerate its texture maps. Because that work happens asynchronously, the textures refresh over the course of a few frames. Reach for this node — rather than the **[Render Synchronous](render-synchronous.md)** node — when the changes occur during gameplay.

What comes back from the node is a **Render ID**; feed it to the **[On Render Finished](on-render-finished.md)** node to learn when the textures have finished refreshing. You'd only want this if some other action has to line up with the texture update.

Leave the **Force** parameter off and the node updates only those procedural materials not already mid-render. That's the setting to use when you refresh procedural materials each frame; otherwise the render queue can pile up and fall behind.

Turn the **Force** parameter on and the node will render the changes no matter what. Pick this for the occasional procedural-material update, or for a closing update after you've been refreshing every frame and want to be certain the last one isn't dropped.

A sample script using the **Render Asynchronous** node lives at the [example script](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-procedural-material-nodes.md#example-brick-wall-render-asynchronous-script).

**Note**
Should the **Set Input &lt;Type&gt;** nodes leave a procedural material untouched — meaning it carries no pending parameter changes — the **Render Asynchronous** node passes over that material.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/render-asynchronous-node.md#render-asynchronous-node-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/render-asynchronous-node.md#render-asynchronous-node-output)

Illustration: RenderAsynchronous node schedule updates for pending changes for a procedural material. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/render-asynchronous-node.md)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Force | Boolean | Forces the render to be scheduled. Specify `false` for better performance on high frequency updates. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Render ID | Number | Unique ID for the scheduled render process. The value is 0 if a render was not scheduled. |
