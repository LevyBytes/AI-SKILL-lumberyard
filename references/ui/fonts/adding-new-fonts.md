# Adding New Fonts: Adding New Fonts

<a id="source-adding-new-fonts"></a> <a id="source-adding-new-fonts-1"></a>

Each new font you add calls for these files:
+ A font asset – a True Type Font (`.ttf`) or Open Type Font (`.otf`) file
+ A font `.font` file that describes the asset

**To add a new font to your UI**

1. Save the font asset (the `.ttf` or `.otf` file) into your game project directory, for instance `dev\SamplesProject\Font`.

1. Copy an existing `.font` file into your game project's `Font` directory. For reference, these directories (shipped with the Lumberyard project) hold `.font` files:
   + `dev\Engine\Fonts\`
   + `dev\SamplesProject\Fonts\`

1. Rename the `.font` file (keeping the `.font` extension intact). Use whatever descriptive, fitting name suits your purposes.

1. Open the `.font` file and change the following line so it points at your font asset's file name.

```
   <font path="yourFont.ttf" w="512" h="256"/>
```

Once the Asset Processor has handled your font assets, you can pick your font by `[loading the font `.font` file](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-text.md)` inside the **UI Editor** for any text component.
