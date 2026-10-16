# Configuring Font Rendering Quality: Configuring Font Rendering Quality, Font Texture Width and Height Attributes, Character Slots

<a id="source-configuring-font-rendering-quality"></a> <a id="source-configuring-font-rendering-quality-1"></a> <a id="source-font-texture-width-and-height-attributes"></a> <a id="source-character-slots"></a>

Lumberyard's built-in UI system, `LyShine`, draws text from font textures. On-screen text quality depends on the font texture's size, how many character slots it holds, and how large the text itself renders on screen.

Follow this section's procedures to set font size and texture for quality text rendering.

### Font Texture Width and Height Attributes

Fonts are described in XML through `*.font` files. A `.font` file's XML sets various parameters—among them where the source TTF/OTF asset lives and key properties governing how the font renders. The `Engine/Fonts/default-ui.font` file that ships with the Lumberyard project contains the following.

```
<fontshader>
    <font path="Vera.ttf" w="512" h="256"/>    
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

This line governs the font texture resolution.

```
<font path="Vera.ttf" w="512" h="256"/>
```

Here the font texture resolves at 512x256. That resolution, together with the character-slot count, is a key factor in font rendering quality.

### Character Slots

In Lumberyard, a font texture is split logically into equal-sized slots, each giving every character (glyph) the same amount of room. With no extra configuration, the default is 128 unique characters (16 rows * 8 columns).

When you support a language rich in unique characters—Chinese, Japanese, or Korean, say—the default 128 slots may fall short and need more configuration. Otherwise, 128 is likely plenty for most languages. The notes on character slots below go deeper into Lumberyard's font rendering pipeline.

As a string renders, its count of *unique* characters differs from its total character count (its length). The number of slots in a font texture only caps how many unique characters can render in one frame.

For instance, here's a font definition giving a font texture `1 (1x1)` texture slot.

```
<font path="Vera.ttf" w="512" h="512" widthslots="1" heightslots="1"/>
```

The defaults for `widthslots` and `heightslots` are *16* and *8*. As the example shows, though, you can configure the slot count (here `1`). This font can draw one unique character to the screen any number of times, like this string.

AAAA

`AAAA` has 1 unique character and a length of 4. This texture configuration can draw that character without limit (a string of any length) so long as the string holds only that single character. This font can't draw the next string, though.

AABB

With just a single slot available, the texture has no room to hold both the upper-case 'A' glyph and the upper-case 'B' glyph and draw them in one frame. Rendering that string means raising the slot count via the `widthslots` and `heightslots` parameters.

Here's another example.

```
<font path="NotoSansSC-Regular.otf" w="4096" h="4096" widthslots="128" heightslots="128"/>
```

Here the texture is `4096x4096` with `128x128` (16,384) character slots total. Divide the texture size (4096x4096) by the slot count (128x128) and each character gets a 32x32 pixel space. This setup renders over 16,000 unique characters at 32-pixel size in one frame.
