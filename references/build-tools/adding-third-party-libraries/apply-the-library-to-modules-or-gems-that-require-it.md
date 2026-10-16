# Adding Third\-Party Libraries

<a id="source-step-3-apply-the-library-to-modules-or-gems-that-require-it"></a> <a id="source-step-4-configure-and-validate-the-library-definition"></a> <a id="source-updating-a-third-party-library-in-a-gem"></a>

Once the third-party library definition is in place in the gem, that gem gets it automatically by default. For the gem to reach other modules, though, those modules have to add `SUPERLIBRARY` to their `uselib` list.

Any other gems (or the game gem) that need the gem-scoped third-party library have to declare a dependency on the gem that holds the library. So if you want a gem named OurGem to reach the `SuperLibrary` library in MyGem, OurGem's `gem.json` file has to declare a dependency on MyGem.

**Example**
In the `OurGem.gem.json` file, OurGem states its dependency on MyGem:

```
{
    "Dependencies": [
        {
            "Uuid": "981435f1646a4ccfbfd7733920c011b6",
            "VersionConstraints": [
                "~>0.1"
            ],
            "_comment": "MyGem"
        }
    ],
    "GemFormatVersion": 3,
    "Uuid": "1daafa0eaa544f64befb74a1cc719a9c",
    "Name": "OurGem",
    "DisplayName": "Our Gem",
    "Version": "0.1.0",
    "LinkType": "Dynamic",
    "Summary": "Our Gem",
    "Tags": ["Animation"],
    "IconPath": "OurGem.png",
    "EditorModule" : true
}
```

Within the `lumberyard_version\dev\Gems\OurGem\Code\wscript` file, the `uselib` key has to name `SUPERLIBRARY`:

```
def build(bld):
    bld.DefineGem(
        uselib      = ['SUPERLIBRARY'],
        file_list   = ['our_gem.waf_files']
    )
```

### Step 4. Configure and Validate the Library Definition

You're now ready to test your definitions with the Waf `configure` command, which processes third-party definitions. First, though, use the Project Configurator to confirm that the gem carrying the third-party library is enabled for the game project. For more information, see [Enabling Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-using-project-configurator.md).

From the engine root path, run the configure command:

```
   lmbr_waf configure
```

When the `configure` command finishes successfully, the configured values land in the Waf variant cache files within the `BinTemp\c4che` directory.

The entries look much like the ones below in the variant cache file for the Microsoft Visual Studio 2017 profile configuration `lumberyard_version\dev\BinTemp\c4che\win_x64_vs2017_profile_cache.py`.

```
...
INCLUDES_SUPERLIBRARY = ['C:\\MyProj\\Lumberyard-1.16\\Gems\\MyGem\\External\\Include']
...
STLIBPATH_SUPERLIBRARY = ['C:\\MyProj\\Lumberyard-1.16\\Gems\\MyGem\\External\\lib\\win32']
...
STLIB_SUPERLIBRARY = ['superlibrary']
...
```

### Updating a Third-Party Library in a Gem

Updating a third-party library that's defined in a gem doesn't require a brand-new third-party definition file; you can update the one that already exists. As a best practice, drop the third-party library files into a version-named subfolder. For solid dependency tracking, we recommend bumping the gem version whenever you update a third-party library.


Prerequisites: [owning Adding Third\-Party Libraries context](determine-the-location-of-the-third-party-library.md).
