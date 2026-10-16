# Text: Image Tag and Attributes

<a id="source-image-tag-and-attributes"></a>

The `<img>` tag embeds an image inside text.

**Example**

```
<img src="images/icons/button" vAlign="center" height="fontHeight" scale="1.5" yOffset="5" xPadding="6"/>

<img src="images/icons/button" vAlign="bottom" height="100" scale="0.8" yOffset="-3" lPadding="2" rPadding="6"/>
```

Tune your image with the attributes below. Only `src` is mandatory; everything else is optional.

| Attribute | Example | Description |
| --- | --- | --- |
| src | src="images/icons/button" | Asset path of the texture to display. |
| vAlign | vAlign="center" | Where the image sits within the text area. The text area is the full height of the font's tallest glyph. Leave this off and it defaults to `baseline`. |
| height | height="100" | Sets the image height and scales its width to keep the aspect ratio. Leave this off and it defaults to `fontAscent`. |
| scale | scale="0.8" | Multiplies the image by the given scale factor. Omitted, it defaults to 1.0. |
| yOffset | yOffset="-3" | Nudges the image up or down by the given float value in pixels. Omitted, it defaults to `0`. |
| xPadding | xPadding="6" | Puts equal spacing before and after the image by the given float value in pixels. Omitted, it defaults to 0.0. |
| lPadding | lPadding="10" | Puts spacing to the image's left by the given float value in pixels. Omitted, it defaults to 0.0. |
| rPadding | rPadding="2" | Puts spacing to the image's right by the given float value in pixels. Omitted, it defaults to 0.0. |


Prerequisites: [owning section or bus context](markup.md).
