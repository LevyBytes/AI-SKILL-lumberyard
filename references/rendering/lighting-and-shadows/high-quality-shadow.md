# High Quality Shadow: High Quality Shadow, High Quality Shadow Component Properties

<a id="source-high-quality-shadow"></a> <a id="source-high-quality-shadow-1"></a> <a id="source-high-quality-shadow-component-properties"></a> <a id="source-high-quality-shadow-2"></a>

****

| --- |
| This feature is in [preview] release and is subject to change.  |

Granting an entity its own shadow map at a resolution beyond what a global shadow map can deliver is what the **High Quality Shadow** component is for. It works on light coming from the sun and yields crisp, sharply defined shadows. Save it for main characters or standout elements whose look you want to sharpen.

Since this component can tax performance and memory, use it sparingly. Because of that, toggling the **Enabled** setting on the fly as performance demands shift over the game can be handy. The **[Set Enabled](set-shadow-enabled.md)** node lets you turn the **High Quality Shadow** component on or off from the **Script Canvas** editor. For instance, if your main character carries a high quality shadow, you can switch it on during cutscenes and off during gameplay.

For details, see [Shadow Nodes](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-shadow-scripting-nodes.md).

### High Quality Shadow Component Properties

These are the properties on the **High Quality Shadow** component:

**Enabled**
Turns on the shadow map.

**Const Bias**
Keeps self shadow artifacts at bay.

**Slope Bias**
Keeps self shadow artifacts at bay.

**Jitter**
The filter kernel size, which directly drives how soft the shadow looks.

**Bounding Box Scale**
Sets the scale factor applied to the selected entity's bounding box. Handy when the engine bounding box comes out too small or too large.

**Shadow Map Size**
Sets the dimensions of the custom shadow map. The value rounds automatically up to the next power of two.

### High Quality Shadow

Within the **Script Canvas** editor, the following **High Quality Shadow** nodes let you drive effects on the **[High Quality Shadow](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-high-quality-shadow.md)** component.

**Topics**
+ [Get Enabled](get-shadow-enabled.md)
+ [Set Enabled](set-shadow-enabled.md)
