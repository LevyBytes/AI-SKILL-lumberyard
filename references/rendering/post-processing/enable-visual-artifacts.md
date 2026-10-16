# Enable Visual Artifacts: Enable Visual Artifacts, Inputs, Outputs

<a id="source-enable-visual-artifacts"></a> <a id="source-enable-visual-artifacts-1"></a> <a id="source-inputs-9"></a> <a id="source-outputs-9"></a>

Recreates the look of vintage television sets, including grain, vsync, and interlacing. You can confine the effect to a texture mask or let it cover the whole screen.

For turning the effect off, refer to [Disable Visual Artifacts](disable-visual-artifacts.md).

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-visual-artifacts-node.md#enable-visual-artifacts-note-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-visual-artifacts-node.md#enable-visual-artifacts-node-output)

(Figure: enablevisualartifacts, enablevisualartifactsnode)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| VSync | Number | Amount of vsync (vertical sync) visible. |
| VSync Frequency | Number | Frequency of the vertical sync. |
| Interlacing | Number | Amount of interlacing visible. |
| Interlacing Tiling | Number | Amount of interlacing tiling. |
| Interlacing Rotation | Number | Amount of interlacing rotation. |
| Sync Wave Phase | Number | Sync wave phase. |
| Sync Wave Frequency | Number | Sync wave frequency. |
| Sync Wave Amplitude | Number | Sync wave amplitude. |
| Chroma Shift | Number | Chromatic shift. |
| Grain | Number | Amount of image grain. |
| Color Tint | Number | Amount of color tinting. |
| Texture Name | String | Visual artifacts mask texture. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
