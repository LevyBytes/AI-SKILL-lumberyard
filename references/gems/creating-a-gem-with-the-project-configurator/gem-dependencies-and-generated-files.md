# Creating a Gem with the Project Configurator: Complete literal source example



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
   + For a **Code & Assets** gem, you must [build your project](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/game-build-intro.md).
   + For an **Assets Only** gem, building the project isn't necessary.
