# Adding C\+\+ Code to a Lumberyard Game with Gems

<a id="source-code-directory-contents"></a> <a id="source-updating-gem-code"></a> <a id="source-adding-an-external-third-party-library-to-a-gem"></a> <a id="source-adding-new-source-c-files-to-gems"></a>

By default, Lumberyard populates the `\dev\Gems\<gem name>\Code` subdirectory with these items:

****

| **Item** | **Location** |
| --- | --- |
| An empty [EBus](../../engine-apis/reflection-and-serialization/behavior-context/enums.md) include file that is named after the gem. | \Include&lt;gem name&gt;&lt;gem name&gt;Bus.h |
| The AZ module for the gem | \Source&lt;gem name&gt;Module.cpp |
| The default systems component files | `\Source\<gem name>SystemComponent.h` `\Source\<gem name>SystemComponent.cpp` |
| Standard precompiled header files | `\Source\StdAfx.h` `\Source\StdAfx.cpp` |
| Skeleton unit test source file | \Tests&lt;gem name&gt;Test.cpp |

Lumberyard also drops several [Waf](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-intro.md)-related files into the `\dev\Gems\<gem name>\Code` subdirectory. These files lay out the source code content along with how the gem is defined and compiled.

****

| **Item** | **Location** |
| --- | --- |
| Manifest file for the Waf build of the gem | &lt;gem name&gt;.waf_files |
| Manifest file that lists additional files to for test configuration builds (for example, Tests/&lt;gem name&gt;Test.cpp) | &lt;gem name&gt;_tests.waf_files |
| Waf build script file that defines the gem | wscript |

For the manifest that drives the source code, Lumberyard's Waf `waf_files` schema is used to spell out the source files, the Microsoft Visual Studio filter they belong to, and their [uber](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-uber-files.md) file grouping. Here is what the default `<gem name>.waf_files` produced by the Project Configurator looks like:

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

Any Lumberyard third-party library is fair game for a gem, including a private third-party library of its own. To register a private third-party library for a gem, drop a third-party configuration file into the gem's `\3rdParty` directory. For more information, see [Adding Third-Party Libraries](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-adding-third-party-libraries.md).

Once you point the configuration file at an external third-party library, that library can be pulled in as a gem dependency by way of the Waf dependency mechanism. For information about third-party library configuration files, see [Creating Third-Party Library Configuration Files for Waf](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-third-party-library-configurations.md).

Two conventions exist in Waf for wiring up dependencies on third-party libraries: `uselib` and `use`. As a wscript keyword, `uselib` sets a module up to link against a library's include path, library path, and library. When a gem pulls in its gem-specific library through `uselib`, that library serves the gem alone, only for compiling and linking.

The `use` convention works much like `uselib`, except that it recursively passes the library's dependencies on to whichever module adds the dependency. When a gem pulls in its gem-specific library through `use`, the library propagates recursively. That means enabling the gem also hands the gem-specific third-party library to the game project or to dependent gems.

### Adding New Source C++ Files to Gems

Bringing source code (C++ or Qt, for instance) into a gem is done through Lumberyard's [Using the Waf Build System](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-intro.md). Put internal source files (those not meant to leave the gem) in the `\Code\Source` directory. Put header files that projects or other gems may include in the `\Code\Include\<gem name>\` directory. Put any extra unit tests in the `\Code\Tests` directory.

**To add code files to a gem**

1. Drop the files at their destination. For the sake of consistency, we suggest keeping source files somewhere within the `\Code` directory.

1. Register the source files in the Waf manifest `waf_files` file. Using the format laid out earlier, add the source file paths to the `<gem name>.waf_files` file, the `<gem name>_test.waf_files` file, or both.

1. In a command prompt window, run `lmbr_waf configure` to set up Waf and rebuild the Microsoft Visual Studio solution.


Prerequisites: [owning section or bus context](creating-and-configuring-gems.md).
