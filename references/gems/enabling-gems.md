# Enabling Gems: Enabling Gems

<a id="source-enabling-gems"></a> <a id="source-enabling-gems-1"></a>

Gems get turned on either with the Project Configurator or from a command line. For the command-line route, see [Gems Commands](../projects/gems-commands.md).

**To enable gems with the Project Configurator**

1. Open the Lumberyard Project Configurator, located at `lumberyard-version\dev\Bin64BuildPlatform\ProjectConfigurator.exe`. For example, when using Visual Studio 2017 as your build platform, the Project Configurator is located at `lumberyard-version\dev\Bin64vc141\ProjectConfigurator.exe`.

1. In the Project Configurator, pick your active game project and choose **Set as default**.

1. Click **Enable Gems**.
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-using-project-configurator.md)

1. Tick the gems you want enabled.
Illustration: Gems add assets and features to your game project in Lumberyard. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-using-project-configurator.md)).

1. Click **Save**.

1. Should any of the gems you turned on be labeled **CODE & ASSETS**, you'll have to build the game project before those gems show up in Lumberyard Editor. If everything you enabled was labeled **ASSETS ONLY**, no build is needed before you open the project in Lumberyard Editor.

For more, see [Building Lumberyard projects](../projects/building-lumberyard-projects.md).
Illustration: Gems that include codes and assets require building your game project. Build your game project using the lmbr_waf build command to enable gems. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-using-project-configurator.md)).
