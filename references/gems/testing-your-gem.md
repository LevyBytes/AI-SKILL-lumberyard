# Testing Your Gem: Testing Your Gem

<a id="source-testing-your-gem"></a> <a id="source-testing-your-gem-1"></a>

With your assets now sitting inside the gem's directory structure, you can switch the new gem on in your game project and put it to the test in Lumberyard.

**To enable and test your new gem**

1. Open the Project Configurator one of two ways:
   + Open Lumberyard Setup Assistant and, on the **Summary** page, click **Configure project**.
   + Launch the Lumberyard Project Configurator straight from `lumberyard-version\dev\Bin64BuildPlatform\ProjectConfigurator.exe`. For example, when using Visual Studio 2017 as your build platform, the Project Configurator is located at `lumberyard-version\dev\Bin64vc141\ProjectConfigurator.exe`.

1. [Enable](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-using-project-configurator.md) your new gem.

1. Close the **Project Configurator**.

1. Start Lumberyard and open a level.

1. Drop the gem's assets into your scene with the **Asset Browser** and confirm they look the way you intended. If they don't, double-check that the directories are set up correctly.
