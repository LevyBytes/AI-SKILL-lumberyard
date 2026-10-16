# Gem Structure: Wscript and Modules, Gem List File – gems.json, Accessing Gems in Code

<a id="source-wscript-and-modules"></a> <a id="source-gem-list-file--gemsjson"></a> <a id="source-accessing-gems-in-code"></a>

For a gem to build correctly, its `wscript` has to call `bld.DefineGem(...)`. The `DefineGem` function takes keyword arguments that map each module's name to a dictionary holding that module's build settings. When a module has no name, its build settings can go straight into the `DefineGem()` call itself.

Every module gets these default settings applied:
+ `target`: `gem_name_module_name`

If the module does not have a name, the default value is `gem_name`.
+ `file_list`: `gem_name_module_name.waf_files`

If the module does not have a name, the default value is `gem_name.waf_files`
+ `test file_list`: `gem_name_module_name_tests.waf_files`

If this file exists, it is automatically added to the `file_list` when building tests.
+ `vs_filter`: `"Gems"`
+ `output_file_name`: `Gem.gem_name.module_name.gem_uuid.gem_version`

If the module does not have a name, the default value is `Gem.gem_name.gem_uuid.gem_version`.
+ `platforms`: `all`

For `Builder` and `EditorModule` module types, the default value is: `['win', 'darwin']`.

For more information, see [Module Types](module-types.md).
**Note**
Overriding this value is not recommended.
+ `configurations`: `all`

For `Builder` and `EditorModule` module types, the default value is: `['debug_all', 'profile_all']`.
**Note**
Overriding this value is not recommended.
+ `includes`: `['Include', 'Source']`

This also contains the include path of all dependencies.
+ `pch`: 'StdAfx.cpp'
+ `use`: All modules that require linking from all dependencies.

For more on `waf` and `wscript` files, see [Using the Waf Build System](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-intro.md).

### Gem List File – gems.json

Each project directory has its `gems.json` list file at the root. For the Samples Project, say, that `gems.json` sits in the `lumberyard_version\dev\SamplesProject` directory. The example file here enumerates every gem the game project uses.

**Example**

```
{
    "GemListFormatVersion": 2,                           // Required
    "Gems": [
        {
            "Path": "Gems/Rain",                         // Required
            "Uuid": "e5f049ad7f534847a89c27b7339cf6a6",  // Required
            "Version": "0.1.0",                          // Required
            "_comment": "Rain"                           // Optional, useful comment
        }
    ]
}
```

### Accessing Gems in Code

Reaching a gem from code looks like the example below:

```
#include <GemName/GemNameBus.h>
//...
EBUS_EVENT(GemName::GemNameRequestBus, MyFunction, withArgs);
```


Prerequisites: [owning Gem Structure context](gem-assets.md).
