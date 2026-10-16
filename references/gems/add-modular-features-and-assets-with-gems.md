# Add modular features and assets with Gems: Add modular features and assets with Gems

<a id="source-add-modular-features-and-assets-with-gems"></a> <a id="source-add-modular-features-and-assets-with-gems-1"></a>

Gems bundle code and assets together to extend your game projects. Through [Programming with Gems](programming-with-gems.md) you can pick exactly the features and assets a project needs and leave the unneeded components out. The full set that ships with the engine is listed in [Gems Available in Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-ref.md).

There are two kinds of Gem in Lumberyard:
+ **Code & Assets** – Bundles assets together with code that acts on those assets.
+ **Assets Only** – Bundles assets alone, with no code.

You'll find every Lumberyard gem in this directory:

`lumberyard_version\dev\Gems`

Whatever gems you turn on are picked up and built automatically by the integrated [Using the Waf Build System](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-intro.md).

**Note**
Enabling **Code & Assets** Gems requires that you tick the **Compile the game code** option in Lumberyard Setup Assistant; **Assets Only** gems don't need it. See [Running Lumberyard Setup Assistant](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-launcher-using.md) for details.

Gems can be turned on either through the [Project Configurator](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-projects.md) or via the command line (`[`Lmbr.exe`](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lmbr-exe.md)`).

**Topics**
+ [Enabling Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-using-project-configurator.md)
+ [Creating a Gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems-creating.md)
+ [Programming with Gems](programming-with-gems.md)
+ [Gems Available in Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-ref.md)
