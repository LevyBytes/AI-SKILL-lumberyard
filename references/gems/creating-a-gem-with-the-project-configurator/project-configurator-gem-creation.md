# Creating a Gem with the Project Configurator

<a id="source-creating-a-gem-with-the-project-configurator"></a> <a id="source-creating-a-gem-with-the-project-configurator-1"></a>

Spin up a fresh, empty gem with Project Configurator.

1. Open the Lumberyard Project Configurator, located at `lumberyard-version\dev\Bin64BuildPlatform\ProjectConfigurator.exe`. For example, when using Visual Studio 2017 as your build platform, the Project Configurator is located at `lumberyard-version\dev\Bin64vc141\ProjectConfigurator.exe`.

1. Pick the project, then click **Enable Gems**.

1. On the gems page for the game project you picked, click **Create a new Gem**.
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems-creating-a-new-gem-projconf.md)

1. Within the **Create a new gem** dialog box:

1. In **Name**, type a name for the gem (***MyNewGem***, say). It has to begin with a letter, and from there on only alphanumeric characters and the underscore are permitted — no other special characters and no spaces.

1. (Optional) In **Summary**, type a description of the gem.

Hyperlinks are supported here too, via a plain html anchor tag. If you're typing straight into the **Summary** field inside the Project Configurator, use this syntax:

**Amazon**

If instead you're editing the `Summary` parameter in the `gem.json` file, use this syntax:

```
       "Summary": "<a href=\"http:\/\/www.amazon.com\">Amazon<\/a>",
```


1. In **Type**, choose **Code & Assets** or **Assets Only**.
      + **Code & Assets** – Contains assets as well as code that performs certain functions upon the assets.
      + **Assets Only** – Contains only assets and no code.

1. Choose **Create Gem**.
Illustration: Create your own gems to use for your game project in Lumberyard. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems-creating-a-new-gem-projconf.md)).

1. Close the Project Configurator.

For both 'Assets Only' and 'Code & Assets' gems, the following directories and files appear in `\dev\Gems\gem_name\`:
   + `Assets` – Directory of assets for your gem, such as materials, models, textures, and audio files. The AZ::IO system automatically includes this directory so that you can reference assets provided by your gem. For example, if you have a material file, `\Assets\materials\MyMaterial.mtl`, you can reference it in your code with the path `materials\MyMaterial.mtl`.
**Note**
If this directory is not present, you can manually add it. If you don't have any assets in your gem, you can remove this folder.
   + `Gem.json` – Metadata for this gem. Do not modify the `Uuid` or `Name` fields. You can specify the following gem metadata fields:
     + `Version` – `n.n.n` (numerical values only).

Gem revision is not supported, so you should not plan to increment the revision after shipping the gem.
     + `DisplayName` – Friendly display name. Can contain spaces.
     + `Tags` – Searchable tags that are displayed in Project Configurator under the gem's summary. Enter this as a comma-separated list of strings.
     + `IconPath` – Path to the gem's display icon.
     + `Summary` – Detailed description of the gem. This parameter supports hyperlinks. To specify a hyperlink, use the following syntax:

```
       "Summary": "<a href=\"http:\/\/www.amazon.com\">Amazon<\/a>",
```

 + `Dependencies` – You can specify a dependency on another gem or on an engine version. Edit the `_comment` metadata.
