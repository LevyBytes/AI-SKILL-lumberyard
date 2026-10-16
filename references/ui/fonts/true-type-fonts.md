# TrueType Fonts: TrueType Fonts, Supported Features, Useful Console Commands

<a id="source-truetype-fonts"></a> <a id="source-truetype-fonts-1"></a> <a id="source-supported-features"></a> <a id="source-useful-console-commands"></a>

Text on screen is rendered from font textures, and CryFont is what generates them. To see the range of font-rendering features, turn on the `r_DebugFontRendering` console variable. See [Configuring Console Variables](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md#configuring-console-variables-cvars) for more.

Its output does double duty: it exercises the functionality and serves as living documentation of how each feature is used.

### Supported Features

CryFont covers the features below:
+  Font shaders – Control how fonts look. They support multiple passes, each with its own offset and color, so you can produce shadows or outlines. The XML below is a sample font shader.

```
  <fontshader>
    <font path="VeraMono.ttf" w="288" h="416"/>
    <effect name="default">
      <pass>
        <color r="0" g="0" b="0" a="1"/>
        <pos x="1" y="1"/>
      </pass>
    </effect>
    <effect name="console">
      <pass>
        <color r="0" g="0" b="0" a="0.5"/>
        <pos x="2" y="2"/>
      </pass>
    </effect>
  </fontshader>
```

On the XML font element, the *w* and *h* attributes give the font texture's width and height. The sequence of passes in the XML sets the order they render in. A `<pass>` carrying no child elements renders with the defaults. Use the `<pos>` tag to shift the font, and the `<color>` tag to choose font color and set transparency (via the alpha channel *a*).
+ Unicode – To conserve memory, the default font omits some Unicode characters, but you're free to swap in others.
+ TrueType fonts as source – Held in a small cache texture. The usual characters are cached ahead of time, though updating them at runtime works fine too.
+ Colored text rendering
+ Adjustable transparency
+ Color variations within a string – Supplying **$0..9** selects whichever of the ten colors you want. To emit a literal $ symbol, write **$$**, and to disable the behavior, write **$o**.
+ Returns and tabs within a string
+ Text alignment
+ Computation of a string's width and height – Used internally to handle center and right alignment.
+ Font size variations – Bilinear filtering permits a little blurring, but with no mipmaps in play this feature is limited under minification.
+ Proportional and monospace fonts
+ Pixel-perfect rendering that maps each texel onto a pixel exactly, for the cleanest possible result.

### Useful Console Commands

The console commands below report on font rendering. See [Configuring Console Variables](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md#configuring-console-variables-cvars) for more.

**r_DebugFontRendering**
Surfaces details about the various font-rendering features — handy for confirming they work and for documenting their use.
+ 0=off
+ 1=display

**r_DumpFontNames**
Logs a list of fonts currently loaded.

**r_DumpFontTexture**
Writes out a chosen font's texture as a bitmap file. Run `r_DumpFontTexture` to retrieve the loaded font names.
