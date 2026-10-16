# Gems and AZ Modules: Gems and AZ Modules, Structure of a Gem, Waf Integration, Gems Built as AZ Modules, About Gem Versioning

<a id="source-gems-and-az-modules"></a> <a id="source-gems-and-az-modules-1"></a> <a id="source-structure-of-a-gem"></a> <a id="source-waf-integration"></a> <a id="source-gems-built-as-az-modules"></a> <a id="source-about-gem-versioning"></a>

The gems system was built to make sharing code between projects easy. A gem is a reusable package of module code and assets that drops into or pulls out of a Lumberyard game with ease. Gems additionally encourage writing code more modularly than the legacy libraries did; each gem, for instance, keeps its public interface code files in its own include folder. Gems additionally bundle package-management metadata — semantic versioning among it — together with a means of declaring that one gem depends on another.

### Structure of a Gem

A gem's directory holds its contents laid out like this:

```
GemDirectory/
    Assets/
        (assets usable to projects)
    Code/
        Include/
            (public interface code files)
        Source/
            (private implementation code files)
        Tests/
            (code files for tests)
        wscript (waf build info)
    gem.json (gem metadata)
```

### Waf Integration

Every game project must spell out, explicitly, the gems it uses. When [Using the Waf Build System](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-intro.md) runs, only the gems actually in use get built. Waf additionally opens a gem's `include/` directory up to whichever gems or projects have declared a dependency on it.

### Gems Built as AZ Modules

Every gem that ships with Lumberyard is built as an AZ module. Build a gem this way and the gem takes on the initialization functions the AZ framework expects. An AZ module gem exposes its public interfaces as [event buses](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md) and slots in more cleanly with the new [component entity system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-intro.md).

Whenever you use the Project Configurator to turn a gem on or off, Lumberyard updates the [application descriptor file](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-system-entities-configuring.md#az-module-system-entities-configuring-app-descriptor-files) to suit, ensuring it references all AZ modules. Should you edit the `dev\<project_asset_directory>\gems.json` gem list by hand, the command below will refresh the application descriptor file:

```
dev\Tools\LmbrSetup\Win\lmbr.exe projects populate-appdescriptors
```

### About Gem Versioning

The `GemFormatVersion` value tracks how a gem is built. Gem version numbers along the lines of `0.1.0` instead point at the gem's API version.

Every gem from Lumberyard 1.4 and earlier (a legacy gem) carries a `GemFormatVersion` value of `2`. From Lumberyard 1.5 onward, all of Lumberyard's bundled gems are AZ modules and carry a `GemFormatVersion` value of `3`. That tells Lumberyard the gem is an AZ module and should be loaded as such.

A gem can additionally bear an API version number such as `0.1.0`, which stands apart from the `GemFormatVersion`. What the API version does is signal API changes to anyone using the gem; a bump in that number means consumers might have to update their code. Consider the Rain gem: its version holds at `0.1.0` right up until the API moves. Were you on the Rain gem shipped with Lumberyard 1.4, the Lumberyard 1.5 one drops in just as readily, no edits to your data or code required.

For more on gems, see [Add modular features and assets with Gems](../gems/add-modular-features-and-assets-with-gems.md).
