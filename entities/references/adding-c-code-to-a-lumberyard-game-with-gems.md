# Adding C Code To A Lumberyard Game With Gems, Registering Your Component

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Adding C\+\+ Code to a Lumberyard Game with Gems; Registering Your Component.

## Adding C\+\+ Code to a Lumberyard Game with Gems

### Adding C++ Code to a Lumberyard Game with Gems

A [gem](gems-system-gems.md) is how you bring C++ code or assets into your Lumberyard game. The pages below walk through building a gem and the assorted ways you can put code inside it.

### Creating and Configuring Gems

There is nothing complicated about making a gem. Follow the steps in [Add modular features and assets with Gems](gems-system-gems.md) to create or turn on a gem for your project. Whatever gem you create or enable ends up in the `\dev\Gems\<gem name>` directory. A gem's folder layout resembles the example that follows. Not every directory shown will necessarily appear in your gem.

```
\3rdParty
\Assets
\Code
    \Include
    \Source
    \Tests
\External
```
+ `3rdParty` – Holds third-party definition files that belong specifically to the gem.
+ `Assets` – Holds assets specific to the gem that get bundled into the game project.
+ `Code\Include` – An extra header include path that the gem adds to a game project using it.
+ `Code\Source` – Holds the gem's source code.
+ `Code\Tests` – Holds unit-test source code for projects compiled in a test configuration.
+ `External` – Holds the gem's own external libraries, the ones it depends on.

### Code Directory Contents

By default, Lumberyard populates the `\dev\Gems\<gem name>\Code` subdirectory with these items:

****

| **Item** | **Location** |
| --- | --- |
| An empty [EBus](ebus-intro.md) include file that is named after the gem. | \Include<gem name><gem name>Bus.h |
| The AZ module for the gem | \Source<gem name>Module.cpp |
| The default systems component files | `\Source\<gem name>SystemComponent.h` `\Source\<gem name>SystemComponent.cpp` |
| Standard precompiled header files | `\Source\StdAfx.h` `\Source\StdAfx.cpp` |
| Skeleton unit test source file | \Tests<gem name>Test.cpp |

Lumberyard also drops several [Waf](waf-intro.md)-related files into the `\dev\Gems\<gem name>\Code` subdirectory. These files lay out the source code content along with how the gem is defined and compiled.

****

| **Item** | **Location** |
| --- | --- |
| Manifest file for the Waf build of the gem | <gem name>.waf_files |
| Manifest file that lists additional files to for test configuration builds (for example, Tests/<gem name>Test.cpp) | <gem name>_tests.waf_files |
| Waf build script file that defines the gem | wscript |

For the manifest that drives the source code, Lumberyard's Waf `waf_files` schema is used to spell out the source files, the Microsoft Visual Studio filter they belong to, and their [uber](waf-uber-files.md) file grouping. Here is what the default `<gem name>.waf_files` produced by the Project Configurator looks like:

```
{
    "none": {
        "Source": [
            "Source/StdAfx.cpp",
            "Source/StdAfx.h"
        ]
    },
    "auto": {
        "Include": [
            "Include/<gem name>/<gem name>Bus.h"
        ],
        "Source": [
            "Source/<gem name>Module.cpp",
            "Source/<gem name>SystemComponent.cpp",
            "Source/<gem name>SystemComponent.h"
        ]
    }
}
```

There are three levels of indentation inside the `.waf_files` file:
+ At the first level sits the uber file mapping for builds that have uber files turned on.
  + `none` lists files kept out of the uber file. Precompiled headers belong here.
  + `auto` lists files that Waf rolls together automatically into modules tuned for compile time.
  + At this level you can also name a fixed uber file (for example, `my_gem_uber_0.cpp`) to deliberately bundle a particular set of files. Everything in that grouping gets merged into `my_gem_uber_0.cpp`. The technique comes in handy for limiting which files get combined, such as operating-system-specific code.
+ The second level stands for the Visual Studio filters, which decide how the files lay out in the Visual Studio solution Waf produces.
  + One special value, `Root`, points at the Microsoft Visual Studio project explorer's top-level node, meaning the file lands in no subdirectory at all.
+ The third level holds paths to the source files relative to where the `waf_files` file itself lives.

### Updating Gem Code

Updating a gem's code means bringing in a third-party library, fresh source files, system components, or dependencies on other gems or Lumberyard modules.

### Adding an External Third-Party Library to a Gem

Any Lumberyard third-party library is fair game for a gem, including a private third-party library of its own. To register a private third-party library for a gem, drop a third-party configuration file into the gem's `\3rdParty` directory. For more information, see [Adding Third-Party Libraries](waf-adding-third-party-libraries.md).

Once you point the configuration file at an external third-party library, that library can be pulled in as a gem dependency by way of the Waf dependency mechanism. For information about third-party library configuration files, see [Creating Third-Party Library Configuration Files for Waf](waf-third-party-library-configurations.md).

Two conventions exist in Waf for wiring up dependencies on third-party libraries: `uselib` and `use`. As a wscript keyword, `uselib` sets a module up to link against a library's include path, library path, and library. When a gem pulls in its gem-specific library through `uselib`, that library serves the gem alone, only for compiling and linking.

The `use` convention works much like `uselib`, except that it recursively passes the library's dependencies on to whichever module adds the dependency. When a gem pulls in its gem-specific library through `use`, the library propagates recursively. That means enabling the gem also hands the gem-specific third-party library to the game project or to dependent gems.

### Adding New Source C++ Files to Gems

Bringing source code (C++ or Qt, for instance) into a gem is done through Lumberyard's [Using the Waf Build System](waf-intro.md). Put internal source files (those not meant to leave the gem) in the `\Code\Source` directory. Put header files that projects or other gems may include in the `\Code\Include\<gem name>\` directory. Put any extra unit tests in the `\Code\Tests` directory.

**To add code files to a gem**

1. Drop the files at their destination. For the sake of consistency, we suggest keeping source files somewhere within the `\Code` directory.

1. Register the source files in the Waf manifest `waf_files` file. Using the format laid out earlier, add the source file paths to the `<gem name>.waf_files` file, the `<gem name>_test.waf_files` file, or both.

1. In a command prompt window, run `lmbr_waf configure` to set up Waf and rebuild the Microsoft Visual Studio solution.

### Adding System Components

Every fresh gem arrives with a default system component named **<gem name>*SystemComponent*. Tailor that system component however your needs dictate. Define as many EBuses as you need in order to talk to the system component. Should you want to bring in extra components, the component descriptor has to be added to the gem's AZ module ( `\Code\Source\<gem name>Module.cpp`). For more information, see [System Components](az-module-system-components.md) and [Creating System Components](component-entity-system-pg-creating-system-components.md).

### Adding Dependencies to a Gem

Beyond depending on gem-specific third-party libraries, your gem can declare dependencies on Lumberyard Engine modules, other gems, or Lumberyard third-party libraries.

#### Adding a Dependency on a Lumberyard Module

You can set any gem up to depend on any of the Lumberyard framework modules below:
+ `AzCore`
+ `AzFramework`
+ `AzGameFramework`
+ `AzQtComponents`
+ `AzToolsFramework`
+ `GridMate`
+ `GridMateForTools`

The Waf `use` mechanism is what you use to declare a dependency on one of these Lumberyard modules. The sample `wscript` file below declares a dependency on `AzFramework`.

```
def build(bld):
    bld.DefineGem(
        # Add custom build options here
        includes    = [bld.Path('Code/CryEngine/CryAction'),
        use         = ['AzFramework'],
    )
```

#### Adding a Dependency on Another Gem

Making gem A depend on gem B is a matter of editing gem A's `gem.json` and wscript files. The example below shows the Twitch gem, which ships with Lumberyard, declaring a dependency on the [HttpRequestor gem](http-requestor-gem.md). You will find this `gems.json` file in the `lumberyard_installation\dev\Gems\Twitch\` directory.

```
{
    "GemFormatVersion": 3,
    "Uuid": "b63e64141fab40b791211ba257632e84",
    "Name": "Twitch",
    "DisplayName": "Twitch",
    "Version": "1.0.0",
    "LinkType": "Dynamic",
    "Summary": "Provides access to the Twitch Commerce SDK, social functions, login, chat, and other APIs.",
    "Tags": ["Twitch","Commerce","SDK","Social"],
    "IconPath": "preview.png",
    "Dependencies": [
        {
            "Uuid": "28479e255bde466e91fc34eec808d9c7",
            "VersionConstraints": [ "~>1.0" ],
            "_comment": "HttpRequestor"
        }
    ]
}
```

In its `Dependencies` section the Twitch gem names the HttpRequestor gem. That `Dependencies` section also carries a `VersionConstraints` section where you can pin versioning requirements.

To declare the dependency on HttpRequestor, the Twitch gem's wscript file relies on the `use` keyword:

```
def build(bld):
    import lumberyard_sdks

file_list = []
    if lumberyard_sdks.does_platform_support_aws_native_sdk(bld):
        file_list.append('twitch.waf_files')
    else:
        file_list.append('lmbraws_unsupported.waf_files')

bld.DefineGem(
        use         =   [   'HttpRequestor',
                            'LmbrAWS'
                        ],
        uselib      =   [   'TWITCHFSDK',
                            'AWS_CPP_SDK_CORE'
                        ],
        includes    =   [],

file_list   = file_list,
        win_file_list = ['twitch_win.waf_files']
    )
```

#### Adding a Dependency on a Third-Party Library for Lumberyard

You can author a gem that uses a Lumberyard third-party library that some other module is also consuming. To pull it off, wire the dependency into the gem with the Waf `uselib` mechanism, as the sample `wscript` file below shows.

```
def build(bld):
    bld.DefineGem(
        # Add custom build options here
        includes    = [bld.Path('Code/CryEngine/CryAction'),
        use         = ['AzFramework'],
        uselib      = ['AWS_CPP_SDK']
 )
```

For more information, see [Adding Third-Party Libraries](waf-adding-third-party-libraries.md) and [Creating Third-Party Library Configuration Files for Waf](waf-third-party-library-configurations.md).

**Note**
Since the recursive behavior of `use` can produce linker errors, duplicate symbol errors above all, `uselib` is the safer pick.

## Registering Your Component

### Registering Your Component

Component registration happens during application startup. You carry it out inside the `AZ::Module class` of whichever module the component is written in.

In the sample module below, descriptors are created for the components declared inside that module.

```
//MyModule.cpp

MyModule::MyModule()
{
    // Create descriptors for components declared within this module.
    m_descriptors.insert(m_descriptors.end(), {
        MyComponent::CreateDescriptor(),
    });
}
```

For more information, see the [The Module Class](az-module-parts.md#az-module-parts-module-class) section of the [Using AZ Modules to Initialize Gems](az-modules-intro.md).
