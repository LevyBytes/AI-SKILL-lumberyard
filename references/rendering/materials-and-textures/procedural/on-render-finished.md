# On Render Finished: On Render Finished, Outputs

<a id="source-on-render-finished"></a> <a id="source-on-render-finished-1"></a> <a id="source-outputs"></a>

Once a procedural material's update has finished rendering, this node fires.

It lets you catch the moment when texture updates queued by the **[Render Asynchronous](render-asynchronous.md)** node have completed.

**Contents**
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/on-render-finished-node.md#on-render-finished-node-output)

Illustration: OnRenderFinished triggers when the procedural material render finishes. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/on-render-finished-node.md)).

To confirm the finished render is the one you care about, match up the **Render ID** values returned by the **[Render Asynchronous](render-asynchronous.md)** and **On Render Finished** nodes. The **Equal To (==)** node handles this, as the example below shows.

Illustration: Verify the Render ID for the Render Asynchronous and On Render Finished nodes. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/on-render-finished-node.md)).

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when a procedural material render update is complete. |
| Render ID | Number | Unique ID for the scheduled render process. |
