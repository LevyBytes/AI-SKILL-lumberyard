# Localizing Game Projects: Localizing Game Projects, Configuring and Loading Localization Data, Tag Definition XML, Localized text XML

<a id="source-localizing-game-projects"></a> <a id="source-localizing-game-projects-1"></a> <a id="source-configuring-and-loading-localization-data"></a> <a id="source-tag-definition-xml"></a> <a id="source-localized-text-xml"></a>

Lumberyard's localization system lets you build multiple-language, region-specific editions of your game.

The system supports Unicode keyboard input along with language-specific loading of font assets.

It enables you to do the following:
+ Readily change localization assets and definitions, which are kept in XML files.
+ Load and unload localized text assets on demand. Such assets are grouped under tags of your choosing.
+ Pull localized text in through the UI system's text component.
+ Lean on the UI Editor to preview your UI across several languages quickly.
+ Tailor the font texture configuration so the engine can render a great many unique characters or glyphs.

### Configuring and Loading Localization Data

Lumberyard works with two principal kinds of localization XML asset:
+ Tag definition XML
+ Localized text XML

Once your assets are prepared and sitting in the preferred spot, consult the Localization System documentation to confirm your game is set to use them.

A game project's default language is English. To switch languages, see Console Variables.

### Tag Definition XML

The **Tag Definition XML** file collects localized text XML files under tag names. It has to be loaded in C++ at runtime, generally during startup.

Here's a look at how the tag definition XML file is laid out:

```
<localization> 
	<init> 
		<entry>text_ui_menus.xml</entry>
	</init> 
    <singleplayer> 
        <entry>text_ui_sp_dialog.xml</entry>
	</singleplayer> 
	<multiplayer> 
        <entry>text_ui_mp_dialog.xml</entry>
	</multiplayer>
</localization>
```

This file belongs inside your game project directory. In the Samples Project, for example, it's at `dev/SamplesProject/libs/Localization/localization.xml`. That said, its exact placement doesn't matter so long as the localization manager can load it at runtime. See Localization Initialization for more.

### Localized text XML

**Localized text XML** files hold the text resources for one particular language. This lets your game project refer to the localization keys, which prompts the localization system to hand back the matching value for whichever language is currently set. See Localizing Text for more.

These files can be edited by hand, in Microsoft Excel, or with most industry-standard CAT tools.

For a sample of an English localized text XML, open `dev/SamplesProject/Localization/English_xml/text_ui_menus.xml`.

For the same localized text XML in Korean, open `dev/SamplesProject/Localization/Korean_xml/text_ui_menus.xml`.
