# Gem Configuration Examples: Gem with a StaticLib Only and Unit Testing

<a id="source-gem-with-a-staticlib-only-and-unit-testing"></a>

In this sample, the gem carries a `StaticLib` module plus a `Standalone` module for unit testing.

```
{
    "GemFormatVersion": 4,                      // Required
    "Uuid": "e5f049ad7f534847a89c27b7339cf6a6", // Required
    "Name": "MyGem",                            // Required
    "Version": "0.1.0",
    "Modules": [
        {
            "Name": "StaticLibrary",
            "Type": "StaticLib"
        },
        {
            "Name": "UnitTestModule",
            "Type": "Standalone",
            "Extends": "StaticLibrary"
        }
    ]
}
```

The gem's `wscript` file follows.

```
def build(bld):
    bld.DefineGem(
        StaticLibrary = dict(
            # The following are the default settings, and do not need to be specified (unless changes are preferred)
            # target    = ['MyGem.Lib'],
            # file_list = ['mygem_lib.waf_files'],
            # vs_filter = ['Gems'],
        )
    )
 
 
    bld.CryEngineModule(
        # The following are the default settings, and do not need to be specified (unless changes are preferred)
        # vs_filter = ['Gems'],
        target          = 'TestGem.UnitTestModule',
        output_file_name = 'TestGemUnitTests',
        file_list = ['mygem_tests.waf_files'],
        platforms   = ['win', 'darwin'],
        configurations = ['debug_test', 'profile_test']
    )
```

**Note**
While the gem has to be listed in your project's `gems.json`, it should be taken out of the `game.xml` and `editor.xml` files.
In Project Configurator, create the gem and apply the edits to its `gem.json` and `wscript` files.
Then do one of the following:
Within a command line window, go to the `lmbr.exe` file and run the command below.

```
      lmbr projects populate-appdescriptors
```

Or, in a text editor, remove the gem's entries from the `game.xml` and `gem.xml` files.


Prerequisites: [owning section or bus context](gem-with-a-game-module.md).
