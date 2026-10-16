# Creating an AZ Module That Is Not a Gem

<a id="source-creating-an-az-module-that-is-not-a-gem"></a> <a id="source-creating-an-az-module-that-is-not-a-gem-1"></a> <a id="source-a-start-with-a-gem"></a> <a id="source-b-modify-the-az-module-declaration"></a> <a id="source-c-remove-cryengine-references-optional"></a>

****

| --- |
| AZ modules are in preview release and subject to change.  |

From Lumberyard 1.5 onward, every gem is itself an AZ module, which makes spinning up a fresh gem the recommended way to get an AZ module. Still, when your project needs an AZ module that specifically cannot be a gem, work through the steps given here.

### A. Start with a Gem

Gems already hold every bit of code an AZ module needs, so the path of least resistance is to spin up a gem and afterward strip the gem-ness back out. A side benefit: your brand-new gem hands the code sensible, intuitive names automatically. For a rundown of what a fresh gem gives you, see [Parts of an AZ Module, Explained](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-parts.md).

**To create and modify a gem**

1. Get going by building a gem through these steps:

1. Launch the Lumberyard Project Configurator, which you'll find at `lumberyard-version\dev\Bin64BuildPlatform\ProjectConfigurator.exe`. With Visual Studio 2017 as the build platform, for instance, that puts the Project Configurator at `lumberyard-version\dev\Bin64vc141\ProjectConfigurator.exe`.

1. Pick your project (the default being **SamplesProject**).

1. Click **Enable Gems**.

1. Click **Create a New Gem**.

1. Supply a name for the module you're creating. (Throughout this page the example sticks with "HelloWorld".)

1. Click **Ok**.

1. Relocate and rename the `code` directory out of the new gem to wherever you'd like it. For instance, move the directory

`dev/Gems/HelloWorld/Code`

to

`dev/Code/<optional subfolder>/HelloWorld`

1. To strip away the gem's remaining noncode pieces, delete the directory `dev/Gems/HelloWorld`.

### B. Modify the AZ Module Declaration

Because an AZ module that isn't a gem must not carry a UUID in its name, you have to adjust the gem's `.cpp` file to suit.

**To modify the `.cpp` file**

1. Strip out the code resembling what's shown here:

```
   // DO NOT MODIFY THIS LINE UNLESS YOU RENAME THE GEM
   // The first parameter should be GemName_GemIdLower
   // The second should be the fully qualified name of the class above
   AZ_DECLARE_MODULE_CLASS(HelloWorld_010c14ae7f0f4eb1939405d439a9481a, HelloWorld::HelloWorldModule)
```

1. Swap the `AZ_DECLARE_MODULE_CLASS` declaration for one following this syntax:

```
   AZ_DECLARE_MODULE_CLASS(HelloWorld, HelloWorld::HelloWorldModule)
```

That first argument (`HelloWorld`) is a unique identifier destined for your `project.json` file, and it ought to match your wscript's `target` field — both of which you'll get to in a later step. As for the second argument, it's simply the fully qualified class name your `.cpp` file already declares.

### C. Remove CryEngine References (Optional)

If your module doesn't touch any CryEngine code (for instance, it never reaches for `gEnv`), carry out these extra steps.

**To remove CryEngine references**

1. Apply the edits below to your `.cpp` file (here, that's `HelloWorldModule.cpp`).

1. Remove `#include <platform_impl.h>`

1. Remove `#include <IGem.h>`

1. Add `#include <AzCore/Module/Module.h>`

1. Change `HelloWorldModule` to inherit directly from `AZ::Module` instead of from `CryHooksModule`.

1. Remove the following include statement from the `StdAfx.h` file:

`#include <platform.h> // Many CryCommon files require that this be included first.`
