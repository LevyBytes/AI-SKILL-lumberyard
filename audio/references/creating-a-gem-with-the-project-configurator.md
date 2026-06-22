# Creating A Gem With The Project Configurator, Concepts

> Lumberyard Audio (Wwise, ATL) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Creating a Gem with the Project Configurator; Concepts.

## Creating a Gem with the Project Configurator

### Creating a Gem with the Project Configurator

Spin up a fresh, empty gem with Project Configurator.

1. Open the Lumberyard Project Configurator, located at `lumberyard-version\dev\Bin64BuildPlatform\ProjectConfigurator.exe`. For example, when using Visual Studio 2017 as your build platform, the Project Configurator is located at `lumberyard-version\dev\Bin64vc141\ProjectConfigurator.exe`.

1. Pick the project, then click **Enable Gems**.

1. On the gems page for the game project you picked, click **Create a new Gem**.
![[Image NOT FOUND]]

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
![[Create your own gems to use for your game project in Lumberyard.]]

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

```
       "Dependencies": [
          {
              "Uuid": "540faf970c994668b5d02c66a39c6625",
              "VersionConstraints": [
                  ">1"
              ],
              "_comment": "zzzTestVer001"
          }
       ],
       ```
   + `preview.png` – Preview image displayed in the **Project Configurator** gem's list.

For 'Code & Assets' gems, the following files and directories are also created (in addition to the files listed above):
   + `Code\gem_name.waf_files` – Waf files json for your gem that specifies which files are built, how files should be combined into uber files, and how files are filtered in the Visual Studio Project.
   + `Code\gem_name_test.waf_files` – Additional files to include when building with the test specification.
   + `Code\wscript` – Waf wscript Python file that defines libraries and other build settings used by your gem.
   + `Code\Include\gem_name\gem_name_Bus.h` – Globally visible header that can be included by any project that uses your gem, or by other gems that depend on it. External code can call into your gem's module and receive events from your module through public event buses. Event buses allow simple and safe function calls between different modules of code.
   + `Code\Source\gem_nameModule.cpp` – Implementation of the `gem_nameModule`. Starting in Lumberyard 1.5, new gems are built around AZ modules. The default module registers one system component, the `gem_nameSystemComponent`.
   + `Code\Source\gem_nameSystemComponent.h` – Header for the `gem_nameSystemComponent` implementation. This component is registered by the `gem_nameModule` and is a handler for the `gem_nameBus`.
   + `Code\Source\gem_nameSystemComponent.cpp` – `gem_nameSystemComponent` implementation. Inside this component are the typical `Activate`, `Deactivate`, `Init`, and `Reflect` methods.
   + `Code\Source\StdAfx.cpp` – `Code\Source\StdAfx.h`
   + `Code\Tests\gem_nameTest.cpp`

1. Build your game project:
   + For a **Code & Assets** gem, you must [build your project](game-build-intro.md).
   + For an **Assets Only** gem, building the project isn't necessary.

## Concepts

### Concepts

### Materials

The properties bundled into a material decide how its [surface](mat-surface-types.md) behaves toward physical forces, neighboring materials, and the surrounding world. Take a metal surface: it's rigid, won't break apart, throws off spark particles when shot, and rings with its own distinctive sound on impact. A grass surface behaves nothing like it — yielding, swaying in wind, kicking up blades of grass and dirt particles when struck, and producing an entirely different sound.

A material's definition also lets you adjust its transparency ([opacity](mat-opacity.md)) along with its [color, specular reflections, glossiness, and glow](mat-color-lighting.md). Both [textures](#graphics-concepts-textures) and [shaders](mat-shaders-intro.md) count among a material's parameters.

### Textures

At heart, a texture is nothing more than a 2D image. That image file might be a digital photograph or any other picture made in Photoshop, a paint program, or some comparable tool.

Lumberyard can pull these images in from `.tif`, `.jpg`, `.png`, `.bmp`, or `.tga` formats. As you browse for them — in the **Material Editor**, say — they show up under their original extensions, yet behind the scenes they're converted into `.dds` texture files.

Textures are how Lumberyard describes the appearance of an object's surface. Stacking several textures lets you control separate facets of how the material looks. The texture-map types Lumberyard recognizes are listed below, and these are the ones you'll reach for most often alongside the default [Illum](shader-ref-illum.md) shader.

[Diffuse](mat-maps-diffuse.md)
Sets the material's base color — perhaps a close photo of marble or wood grain. A diffuse texture isn't required; when a flat color is all you want, supply a diffuse color or tint instead.

[Normal](mat-maps-normal-intro.md)
Fakes surface bumps on the material. A normal map can give a low-polygon mesh the illusion of high-resolution detail. It never alters the real geometry it's mapped onto — it only mimics differences in height. A rock wall wearing a normal map, for example, can seem pitted and raised, catching light and shadow when you look straight at it, yet from a side angle its outline reveals a flat surface.

Specular
Sets how shiny a surface is and what color its reflective highlights take. Bright pixels (white or light tones, say) read as glossy, like metal trim, whereas darker pixels (black, gray, or similar) read as duller, like leather.

[Detail](mat-maps-detail-intro.md)
Adds extra fidelity for close inspection. The map is usually a small image repeated many times across a bigger surface. That detail only registers up close; from afar the object keeps its ordinary look. A boulder, for instance, might pick up scratches, dents, or a pitted texture when seen nearby, and human skin can read as smooth from a distance but show pores and flaws up close. To turn it on, enable **Detail Mapping** under **Shader Generation Params**.

[Heightmap](mat-maps-displacement-intro.md)
Encodes height or elevation as a grayscale image spanning 256 shades, with black marking the lowest points and white the highest. For sprawling terrain, [32-bit heightmaps](terrain-heightmap-import.md) are the recommended choice. Unlike normal mapping, a heightmap actually reshapes the geometry of whatever it's applied to — which matters a great deal for terrain, since objects and players have to react to those elevation shifts. Within the **Material Editor**, Lumberyard's heightmap setting can drive offset bump mapping, [POM], silhouette POM, and displacement mapping.

Emittance Multiplier
Multiplies the emissive color with RGB texture.

[Decal Opacity](mat-maps-decal-intro.md)
Alpha mask used for decal entities. To use, enable **Decal** under **Shader Generation Params**.

Emittance
Multiplies the emissive color with RGB texture. Emissive alpha mask is contained in alpha channel.

### Shaders

[Shaders](mat-shaders-intro.md) lean on real physical laws and material properties to model the way light striking an object behaves. The payoff is that materials stay believable as the lighting around them changes. Shaders fall into two broad camps — metallic and nonmetallic. Iron, gold, and copper are metallic examples, while plastic, stone, wood, skin, and glass are nonmetallic. A single shader can also blend metal and nonmetal together.
