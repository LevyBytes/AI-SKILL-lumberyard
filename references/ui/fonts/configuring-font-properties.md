# Configuring Font Properties

<a id="source-configuring-font-properties-using-parameters-to-adjust-the-animation-during-runtime-using-actor-lods-to-optimize-game-performance-adding-touch-collision-bending-effects-"></a> <a id="source-overview"></a> <a id="source-configuring-font-properties"></a> <a id="source-configuring-font-properties-1"></a> <a id="source-font-tag-attributes"></a>

You set how your UI font looks by configuring various properties that govern its appearance and use.

Those properties live in the `.font` file, an XML file. The example below is the default UI font XML, found at `Engine/Fonts/default-ui.font`.

```
<fontshader>
    <font path="Vera.ttf" fontsize="32"/>    
    <effect name="default">
        <pass>
        </pass>
    </effect>
    <effect name="drop_shadow">
        <pass>
        </pass>
        <pass>
            <color r="0" g="0" b="0" a="1"/>
            <pos x="1" y="1"/>
        </pass>
</effect>
</fontshader>
```

This default UI font XML draws on the Vera font. It sets up a font texture able to hold 128 unique characters or glyphs at 32x32 pixels each. Two representations are defined, tagged `default` and `drop_shadow`. Under `default`, the font renders straight. Under `drop_shadow`, the font first renders straight, then a second pass renders it in black offset 1 pixel from the first—producing a simple character shadow.

**Note**
A font can belong to a font family (with a `.fontfamily` extension), though a standalone font outside any family works too. For more on font families, see [Creating Font Families](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-fonts-create-font-families.md).

Use these tags, attributes, and values to define your font's key features.

| Tag | Description | Attributes |
| --- | --- | --- |
| font | Carries the essential attributes—asset path, size, and the font's remaining qualities. | See [Font Tag Attributes](configuring-font-properties.md). |
| effect | Serves as the parent for its pass children. Groups the pass tags that make up the effect. | name – Name of the effect. |
| effectfile | Names the path to an XML file holding effect tags. | path – String giving the path to an XML file with effect tags. |
| pass | A child of the `effect` tag. A single `effect` can carry several `pass` children. Defines one render pass of the text with various parameters affecting how it renders. Stacking `pass` tags layers their effects for a distinctive look. | Has no attributes. Acts as parent to the child tags below, which set up text effects. |
| color | A text effect that is a child of the pass tag. Sets the text color. | Uses the following attributes to set the effect's intensity with floating-point values. Minimum: `0.0` Maximum: `1.0f` |
| pos or offset | A text effect that is a child of the pass tag. Sets where the text sits. | Uses the following attributes to set text position with integer values: |
| blend or blending | A text effect that is a child of the pass tag. Sets the text's alpha blending behavior. | Uses the following attributes to set the text's alpha blending behavior: Uses the following values for the `src` and `dst` attributes: Uses the following values for the `type` attribute: |

### Font Tag Attributes

`Font` tag attributes pin down a font's critical attributes—where the TTF/OTF display asset sits, along with others that bear on render quality.

**Note**
Most of these attributes bear directly on font rendering quality. For more, see [Configuring Font Rendering Quality](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-fonts-rendering.md).

| Attribute | Example | Description |
| --- | --- | --- |
| path |  | Type: String Path to the TTF or OTF font file asset. |
| fontsize | < ... fontsize="32"/> | Type: Integer Sets, in pixels, the square dimension of each glyph (character) slot held within the font texture. Match it to the rendering size for pixel-perfect quality. |
| w | < ... w="512" h="256" /> | Type: Integer Sets, in pixels, the width of the font texture. |
| h | < ... w="512" h="256" /> | Type: Integer Sets, in pixels, the width of the font texture. |
| widthslots |  | Type: Integer Default: 16 Sets how many character or glyph slots run along the font texture's X axis. Here the texture is 512x512 with width and height slots both at 8, giving each character a 64x64 space. |
| heightslots | < ... widthslots="8" heightslots="8" /> | Type: Integer Default: 8 Sets how many character or glyph slots run along the font texture's y-axis. |
| sizeratio | < ... sizeratio="0.6" /> | Type: Float Default: 0.8 Scales characters or glyphs uniformly as they render into the font texture. The default is usually best; adjust it for fonts with odd proportions, such as very tall or very wide ones. |
| sizebehavior | < ... sizebehavior="rerender" /> | Type: String Value: rerender Re-renders text at its new size. Sharpens font quality when the rendered text size differs from the texture's glyph slot size. As text size shifts, a plain scale transform applies, and quality drops noticeably whether text grows or shrinks. Re-rendering can recover that quality, depending on the font. Because re-rendering costs time, it's a poor fit for cases like animated text that resizes constantly. |
| hintbehavior | < ... hintbehavior="nohinting" /> | Type: String Sets the font's hinting properties. Possible values: |
| hintstyle | < ... hintstyle="light" /> | Type: String Sets how hinted text looks. Possible values: |
| smooth | < ... smooth="blur" smooth_amount="3" /> | Type: String Sets the smoothing applied to the font. How much smoothing applies is set by the `smooth_amount` attribute. Possible values: |
| smooth_amount | < ... smooth="supersample" smooth_amount="1" /> | Type: Integer Sets how much smoothing applies to the font. Which kind of smoothing applies is set by the `smooth` attribute. |
