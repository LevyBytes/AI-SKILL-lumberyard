# Configuring Font Rendering Quality: Font Size

<a id="source-font-size"></a>

Because a font texture forms a logical grid, a simple calculation gives each character its real estate:
+ Font texture width / `widthslots` = slot width
+ Font texture height / `heightslots` = slot height

Here `widthslots` is the count of slots across the texture's width (x-axis) and `heightslots` is the count across its height (y-axis).

In the `default-ui.font` example from the prior section, the texture was 512x256. Taking the character slots at their defaults (16x8):
+ 512 / 16 = 32 (slot width)
+ 256 / 8 = 32 (slot height)

So a 512x256 font texture renders pixel-perfect characters at 32x32 pixels.

Grasping these calculations helps you settle on the right font texture size for your game UI.

**To determine the right font texture size for your game UI**

1. `[Create the font `.font` file](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-fonts-adding-fonts.md#create-font-xml-file)` for the font you'll use.

1. Begin with an arbitrary font texture size, such as the 512x256 from the earlier example.

1. Use the **UI Editor** to mock up a canvas whose elements carry text components using your `.font` file.

1. In the **UI Editor**'s **Properties** pane, under **Text** and then **Font Size**, try out font sizes until you land on the one that suits your case.

1. Once you've settled on the font size, apply the formula below to work out the font texture width and height:
   + Texture width = Font size * `widthslots`
   + Texture height = Font size * `heightslots`
**Note**
The default for `widthslots` and `heightslots` is *16* and *8*, giving 128 total slots. When you need to render more than 128 unique characters per frame—for example with Chinese, Japanese, or Korean—raise these values to match.

1. Edit your `.font` to use the texture size you calculated.

**Note**

Font texture sizes need not be a power of 2 (128, 256, 512, 1024, 2048, and so on). The width does have to be a multiple of `widthslots` (default 16), and the height a multiple of `heightslots` (default 8).
You can keep several `.font` files pointing at the same TTF/OTF file yet carrying different font texture sizes.
For instance, some caption text might only ever appear small, while other screens—a menu, perhaps—want the same look and feel from the same font but larger, and so need a higher-resolution texture. Separate `.font` files for each case, each with texture settings tuned for ideal quality, get you there.


Prerequisites: [owning Configuring Font Rendering Quality context](font-texture-width-and-height-attributes.md).
