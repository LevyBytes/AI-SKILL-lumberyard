# Creating Third\-Party Library Configuration Files for Waf: Shared Libraries, Mixed Shared and Static Libraries, Using Aliases

<a id="source-shared-libraries"></a> <a id="source-mixed-shared-and-static-libraries"></a> <a id="source-using-aliases"></a>

Shared libraries carry more complexity than static ones. A shared library has to declare an include path, an import library path, a shared library path, shared library file names, and, optionally, program database (`.pdb`) files. The third-party library configuration file below holds a shared-library definition.

**Example**
**`boostpython.json`**

```
{
   "name": "boostpython",
   "source": "@3P:boost@",
   "description": "Boost header library including python support libraries",
   "defines": [],
   "lib_required": "False",
   "platform": {
      "win_x64_vs2017": {
         "includes": [
            "."
         ],
         "importlibpath": [
            "lib/windows/x64"
         ],
         "sharedlibpath": [
            "lib/windows/x64"
         ],
         "import_debug": [
            "boost_python-vc140-mt-gd-1_61.lib"
         ],
         "import_release": [
            "boost_python-vc140-mt-1_61.lib"
         ],
         "shared_debug": [
            "boost_python-vc140-mt-gd-1_61.dll"
         ],
         "shared_release": [
            "boost_python-vc140-mt-1_61.dll"
         ],
         "pdb_debug": [
            "boost_python-vc140-mt-gd-1_61.pdb"
         ]
      },
      ....
```

Attributes for shared library configuration files are described in the table that follows.

****

| Attribute | Description |
| --- | --- |
| importlibpath | Path to the import library that declares the exported symbols against which the dependent project or module links. |
| sharedlibpath | Path to the binaries of the shared library (the .dll file). |
| import | File names of the import libraries against which the dependent project or modules will link to get the exported symbols. |
| shared | File names of the binaries of the shared libraries. |
| pdb | File names of any pdbs that can be optionally copied over with the .dll file. |

On top of supplying the paths for header inclusion and linking, Lumberyard Waf additionally copies the shared library and PDB files into the location where the dependent project or module is built.

### Mixed Shared and Static Libraries

There are cases where a third-party library is static on certain platforms yet shared on others. To cover them, you can declare a mix of static and shared libraries per platform.

### Using Aliases

The sections that follow explain how aliases for libraries, platforms, and paths can streamline the configuration file.


Prerequisites: [owning command, object or section context](key-features.md).
