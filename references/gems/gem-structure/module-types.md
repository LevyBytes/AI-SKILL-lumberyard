# Gem Structure: Module Types, Gem Code

<a id="source-module-types"></a> <a id="source-gem-code"></a>

The module types and how each is defined follow below. For sample gems that define module types, see [Gem Configuration Examples](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gem-configuration-examples.md).

**GameModule**
This is the most elementary module type — if you've used gems before, your gems turn one out by default. Lumberyard Setup Assistant and Lumberyard Editor are what load these.
If a gem holds more than one `GameModule` type, you may leave off the `Name` field for a single `GameModule`. That keeps the gem's product `.dll` file under the same name when you move up to `GemFormatVersion` 4.

**EditorModule**
Loaded by Lumberyard Editor. When an `EditorModule` extends a `GameModule`, Lumberyard Editor loads the `EditorModule` in place of the `GameModule`. This comes in useful when an `EditorModule` holds the same components as a `GameModule` plus their editor components.

**StaticLib**
A module type worth using when your gem carries helper code that links into every dependent of the gem, or when your gem offers only statically usable code. This `StaticLib` is linked against by every module in every gem that requires this one.

**Builder**
Used by Asset Processor when it builds assets. See [Creating a Custom Asset Builder](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-builder-custom.md) for more.

### Gem Code

A gem's code lives in its `<GemName>\Code` directory, which holds the following:

**wscript **
The Waf build script the template generates. It carries every build configuration option — target name, include paths, required libs, defines, and so on — and usually needs no editing.
See [Wscript and Modules](wscript-and-modules.md) for more.

**gemname.waf_files**
A JSON listing of every file folded into the game project. Its root object exposes a property per uber file plus a special `NoUberFile` object, and each child object holds a named array of files whose name is the filter applied in the generated projects. The gem template ships a default `.waf_files` list, and every new file you add to your game project belongs here.

**gemname_tests.waf_files**
A JSON listing of all of a gem's test files, formatted just like `gemname.waf_files`.

**Include/GemName**
A directory holding the headers that declare the gem's public API.
Other gems are allowed to include it. It shouldn't carry implementations or anything beyond virtual function definitions. The gem template supplies a default `GemNameBus.h` carrying a `GemNameRequestBus` interface that declares the public functionality.
For more, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

**Source**
A directory holding these generated files:
+ `StdAfx.h` – Includes frequently required files.
+ `StdAfx.cpp` – Includes the `StdAfx.h` file.
+ `GemNameSystemComponent.h` – Contains the definition of a system component that handles calls to `GemNameRequestBus`.
+ `GemNameSystemComponent.cpp` – Contains the implementation of the `GemNameSystemComponent` class.
+ `GemNameModule.cpp` – Contains the `AZ::Module` class definition, which is used to register components and do additional component reflection.
**Note**
This class can instead be made to extend `CryHooksModule` (in `IGem.h`) so that `gEnv` is attached for you.

**Tests **
A directory holding your gem's unit tests. Every file in it should be added to `gemname_tests.waf_files`.
`GemNameTest.cpp` – Contains an example for writing gtests for your gem, which are unit test files for your gem.


Prerequisites: [owning Gem Structure context](gem-assets.md).
