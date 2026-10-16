# Creating Font Families: Creating Font Families, Font Family File XML

<a id="source-creating-font-families"></a> <a id="source-creating-font-families-1"></a> <a id="source-font-family-file-xml"></a>

Several font assets can be grouped together into a single font family.

Below is a sample `.fontfamily` file.

```
<fontfamily name="MyFontFamily">
    <font>
        <file path="myfontfamily-regular.xml" />
        <file path="myfontfamily-bold.xml" tags="b" />
        <file path="myfontfamily-italic.xml" tags="i" />
        <file path="myfontfamily-bolditalic.xml" tags="b,i" />
    </font>
</fontfamily>
```

The UI system reads these font family definitions to decide which font asset to apply as it styles text. The asset types you can combine are:
+ **Unstyled** – Font for text with no styling. In the example above, that's `myfontfamily-regular.xml`.
+ **Bold** – Font for text styled bold.
+ **Italic** – Font for text styled italic.
+ **Bold-Italic** – Font for text styled both bold and italic.

### Font Family File XML

You can build a new font family file either by starting a fresh, empty plain text file and typing the contents, or by editing an existing font family file.

**To add a new font family file to your UI**

1. To make a new font family file, pick any one of these:
   + Open Notepad (or a similar program) and save an empty text file with the `.fontfamily` extension.
   + Copy an existing `.fontfamily` file into your game project's `Fonts` directory.

1. Give your `.fontfamily` file a fitting name (keep the `.fontfamily` extension).

1. Open your `.fontfamily` file and edit its contents to set up the font family.

For example:

```
<fontfamily name="MyFontFamily">
    <font>
        <file path="myfontfamily-regular.xml" />
        <file path="myfontfamily-bold.xml" tags="b" />
        <file path="myfontfamily-italic.xml" tags="i" />
        <file path="myfontfamily-bolditalic.xml" tags="b,i" />
    </font>
</fontfamily>
```

Once the Asset Processor has handled your font assets, any text component can adopt the family: inside the **UI Editor**, set the `*.fontfamily` file as its font. For styling text with the family, consult [Text Styling Markup](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-text.md#ui-editor-component-text-styling-markup).

The `.fontfamily` file is XML. For it, the UI system supports the following tags and attributes:

Tag: `fontfamily`
**Attribute**: `name`
The font family's unique name. Each font family name in a project has to be unique, and a `.fontfamily` file may carry just one `fontfamily` tag. You're free, though, to reuse the same font XML files (set by the file tag) across multiple font families.

Tag: `font`
Container tag for the `file` tag.
**Attribute**: `lang`
The language the font files tie to. The files load only when the named language is in use, which lets one font family swap fonts and styling by language.

Tag: `file`
**Attribute**: `path`
The path to the font XML, a TTF or OTF file. Express it relative to where the font family file lives. One font asset may be cited over and over inside a single family and across several families.
**Attribute**: `tags`
This tag is optional. Leave it off and this font file applies when no styling is in effect.
Values:
+ **b** – indicates ** bold tag
+ **i** – indicates * italic tag
+ **b,i** – indicates when both ** bold and * italic tags are applied
