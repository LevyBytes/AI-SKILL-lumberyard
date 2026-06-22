# Creating Third Party Library Configuration Files For Waf, Using Uber Files

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Creating Third\-Party Library Configuration Files for Waf; Using Uber Files.

## Creating Third\-Party Library Configuration Files for Waf

### Creating Third-Party Library Configuration Files for Waf

Bringing third-party libraries into the build is something Lumberyard's Waf build system can do. Waf's `uselib` mechanism handles injecting a third-party library's dependency into any project or module correctly. Within the `wscript` file, the `uselib` attribute names all-caps identifiers standing for the third-party libraries. Those identifiers are defined in `.json` configuration files that may live either in the global `_WAF_\3rdParty` directory or in the gem-specific `3rdParty` directory. Each configuration file carries the library's details, such as include paths, library paths, and linkage information, and additionally records the library's kind: header-only, static, or shared/dynamic.

**Topics**
+ [Key Features](#waf-third-party-library-configurations-key-features)
+ [Supported Library Types](#waf-third-party-library-configurations-supported-library-types)
+ [Using Aliases](#waf-third-party-library-configurations-using-aliases)
+ [Creating Entries for Multiple Related Libraries](#waf-third-party-library-configurations-creating-entries-for-multiple-related-libraries)
+ [Third-Party Library Configuration File Attributes](#waf-third-party-library-configurations-third-party-library-configuration-file-attributes)
+ [Special Reserved Words](#waf-third-party-library-configurations-special-reserved-words)

### Key Features

Among the strengths of the `uselib` mechanism are centralized management plus an abstraction layer that makes reusing the same libraries across Lumberyard projects and modules straightforward.

### Centralized Management

Keeping the build details inside one file centralizes how third-party libraries are managed. That single-file approach also pays off when something changes, such as a different include path or library for the third-party library. These configuration files may be global to the whole engine or gem-specific, depending on which gems are enabled for the game.

### Abstraction

Between the third-party library's details and the project or module that consumes it, the third-party identifiers add an abstraction layer. Because of that layer, no consuming project or module needs you to wire in its library paths and include headers by hand. The `uselib` mechanism, together with the third-party identifier, instead delivers whatever paths, libraries, and custom rules are called for.

Say, for instance, you have two third-party libraries, `StaticLibA` and `DynamicLibB`, and you want to link them into the test project `ProjectOne`. Without the `uselib` system, `ProjectOne`'s `wscript` file would read like the following:

**Example**
**`ProjectOne\wscript`**

```
def build(bld):
    bld.LumberyardSharedLibrary(
        target = 'ProjectOne',
        ...
        includes = ['3rdParty/StaticLibA/includes',
                    '3rdParty/DynamicLibB/includes'],
        win_stlibpath = ['3rdParty/StaticLibA/win32/lib'],
        darwin_stlibpath = ['3rdParty/StaticLibA/osx/lib'],
        ...
        win_libpath = ['3rdParty/DynamicLibB/win32/bin'],
        darwin_libpath = ['3rdParty/DynamicLibB/osx/bin'],
        ...
        lib = ['staticliba', 'dynamiclibb'],
        ...
        win_copy_dependent_files = ['3rdParty/DynamicLibB/win32/bin/dynamiclibb.dll'],
        darwin_copy_dependent_files = ['3rdParty/DynamicLibB/win32/bin/libdynamiclibb.dylib'],
        ...
    )
```

In its place, you could supply the following third-party configuration files for the two libraries, as the examples below show:

**Example**
**`StaticLibA.json`**

```
{
    "name": "STATIC_LIB_A",
    "source": "3rdParty",
    "description": "My Static Library A",
    "includes": "includes",
    "platform": {
        "win_x64_vs2017": {
            "libpath": [
                "win32/lib"
            ],
            "lib": ["staticliba.lib"],
        },
        "darwin_x64": {
            "libpath": [
                "osx/lib"
            ],
            "lib": ["libstaticlibb.a"],
        }
    }
}
```

**Example**
**`DynamicLibB.json`**

```
{
    "name": "DYNAMIC_LIB_B",
    "source": "3rdParty",
    "description": "My Dynamic Library B",
    "includes": "includes",
    "platform": {
        "win_x64_vs2017": {
            "importlibpath": [
                "win32/lib"
            ],
            "import": [
                "dynamiclibb.lib"
            ],
            "shared": [
                "dynamiclibb.dll"
            ]
        },
        "darwin_x64": {
            "importlibpath": [
                "osx/lib"
            ],
            "import": [
                "libdynamiclibb.a"
            ],
            "shared": [
                "libdynamiclibb.dylib"
            ]
        }
    }
}
```

With those in place, `ProjectOne`'s `wscript` declaration shrinks to this:

**Example**
**`ProjectOne\wscript`**

```
def build(bld):
    bld.LumberyardSharedLibrary(
        target = 'ProjectOne',
        ...
        uselib = ['STATIC_LIB_A', 'DYNAMIC_LIB_B'],
        ...
    )
```

Once these third-party configuration files exist, the same simplification carries over to any project or module across Lumberyard.

### Supported Library Types

These library types are supported by third-party configuration files:
+ [Header Only](#waf-third-party-library-configurations-header-only-libraries)
+ [Static](#waf-third-party-library-configurations-static-libraries)
+ [Shared/Dynamic](#waf-third-party-library-configurations-shared-libraries)

**Note**
To keep things simple, the remainder of this topic calls shared/dynamic libraries just 'shared'.

### Header-only Libraries

For a dependent project or module, a header-only library supplies just its include paths and nothing else. The third-party library configuration file in the example below holds a header-only library definition:

**Example**
**`rapidxml.json`**

```
{
    "name": "rapidxml",
    "source": "@3P:rapidxml@",
    "description": "Rapid XML header only library",
    "header_only": "True",
    "includes": [
        "include"
    ],
    "defines": [],
    "lib_required": "False"
}
```

All this short declaration names is the `includes` header path, a subdirectory under the `source` directory. That `source` directory comes from the alias pattern `@3P:`*XXX*`@`. The remaining attributes in this file are described under [Third-Party Library Configuration File Attributes](#waf-third-party-library-configurations-third-party-library-configuration-file-attributes).

### Static Libraries

Configuration files for static third-party libraries spell out header include paths, library include paths, and library names so a dependent project or module can pull them in. The third-party library configuration file in the next example carries a declaration for a simple static library.

**Example**
**`lz4.json`**

```
{
    "name": "lz4",
    "source": "@3P:lz4@",
    "description": "LZ4 Compression Library",
    "includes": [
        "lib"
    ],
    "defines": [],
    "lib_required": "True",
    "shared_required": "False",
    "platform": {
        "win_x64_vs2017": {
            "libpath_debug": [
                "build/win_x64/vc140/debug"
            ],
            "libpath_release": [
                "build/win_x64/vc140/release"
            ],
            "lib": [
                "lz4.lib"
            ]
        },
        "win_x64_vs2019": "@win_x64_vs2017",
        ...
```

#### Platform-Specific Information

On top of the attributes covered for a header-only definition, the example above adds platform-specific values. The `platform` attribute holds a dictionary of target platform sections, and every target platform has to be named here. A target platform that isn't listed simply won't have this third-party library definition applied when it builds. For each platform, static libraries have to give the library path (`libpath`) and the library file names (`lib`) to link against. The `libpath` configuration extension used in the example above is covered later in this topic.

### Shared Libraries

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

### Aliasing Library Lists

You may find the same library list is required across different platform sections of the configuration file. Rather than repeat it, define a list alias that expands into a list of other values. This comes in handy when several shared libraries import libraries whose names are identical.

Define an alias in the configuration file's `aliases` node, which sits under the root node. Add the alias name to the `aliases` node, then list under that name the strings the alias stands for.

In the example below, the `all_foo_lib_names` alias stands for the libraries `foo_library_A` through `foo_library_D`. The library names have to carry no prefixes and no extensions.

**Note**
On some platforms the file-name-to-library-name convention differs. Linux-based libraries, for example, prefix the file name with `lib`, whereas Windows-based ones do not.

Within the `platform` section, the `import`, `shared`, and `pdb` shared-library definitions build their entries with the `${`*<ALIAS>*`}` notation, where *<ALIAS>* is the alias name defined back in the `aliases` section.

```
...
"aliases": {
    "all_foo_lib_names": [
        "foo_library_A",
        "foo_library_B",
        "foo_library_C",
        "foo_library_D"
    ]
},
"platform": {
	"win_x64_vs2017": {
		...
		"import": {
			"${all_foo_lib_names}.lib"
		},
		"shared": {
			"${all_foo_lib_names}.dll"
        },
        "pdb": {
			"${all_foo_lib_names}.pdb"
		}
        ...
     },
...
```

### Aliasing Platform Declarations

Certain target platforms are binary compatible with one another. For those, there's no need to write out a duplicate of an existing configuration section. Instead, swap in the platform attribute string alias `@<platform_name>` in place of another attribute dictionary.

In the example below, `win_x64_vs2017` and `win_x64_vs2019` are binary compatible, so the `@win_x64_vs2017` alias does the job.

```
"platform": {
    "win_x64_vs2017": {
        "libpath_debug": [
            "build/win_x64/vc141/debug"
        ],
        "libpath_release": [
            "build/win_x64/vc141/release"
        ],
        "lib": [
            "foo.lib"
        ]
    },
    "win_x64_vs2019": "@win_x64_vs2017",
...
```

### Aliasing Paths

Aliasing the `source` attribute's path is a frequent practice inside the configuration file. An alias value is written as `@XXXX@`, where the *XXXX* part resolves to an absolute path. Two kinds of path alias are recognized by the third-party configuration file:
+ `@3P:YYYY@` – This alias points at a third-party library that Lumberyard Setup Assistant manages. Such third-party libraries are available globally to the engine, with Lumberyard Setup Assistant handling their location and version separately from the build system. *YYYY* is the SDK identifier that Lumberyard Setup Assistant uses, which differs from the third-party `uselib` identifier Waf uses.
+ `@GEM@` – Valid only for gem-defined third-party libraries, this alias points at the base path of the gem the third-party library is defined from. For details on placing third-party libraries in gems, see [Adding Third-Party Libraries](waf-adding-third-party-libraries.md).

### Creating Entries for Multiple Related Libraries

It may be that your project holds several libraries under one shared root source directory that are related yet serve separate purposes. This section covers how your configuration files can deal with those trickier cases while still letting you benefit from the `uselib` mechanism.

### Build Configuration Filtering

You can constrain attributes by build configuration. A debug library and a release library might, for example, share a name but sit in two separate directories, as in this file structure:

```
/StaticLibA/
    /Include
        static_a.h
    /lib
        /debug
            static_a.lib
        /release
            static_a.lib
```

The configuration file declaration for that file structure appears below. Notice the `lib` attribute appears once while `libpath` appears twice.

```
"include": ["Include"],
"libpath_debug": ["lib/debug"],
"libpath_release": ["lib/release"],
"lib": ["static_a.lib"]
```

When the libraries share a directory but carry different names, the file structure might instead look like this:

```
/StaticLibA/
    /Include
        static_a.h
    /lib
        static_aD.lib
        static_a.lib
```

Here the `libpath` value in the configuration file stays the same, but `lib` takes two values:

```
"include": ["Include"],
"libpath": ["lib"],
"lib_debug": ["static_aD.lib"],
"lib_release": ["static_a.lib"]
```

### Specifying Multiple Identifiers

A third-party library may bundle a suite of libraries arranged into specific categories as needs dictate. In such situations, more than a single identifier can be declared in the configuration file. As long as the library files all sit beneath the one directory named by the `source` attribute, the configuration may name several third-party identifiers.

The example configuration file below defines two third-party identifiers that `uselib` will reference: `water_lib` and `air_lib`. Each `lib` attribute is prefixed with its third-party identifier's name. Both libraries live under the one `elements` library directory and exist on their own as `water_lib.lib` and `air_lib.lib`, and both rely on the same base `element_base.lib` library.

```
{
	"name": [
		"water_lib",
		"air_lib"
	],
	"source": "elements",
	...
	"platform": {
		"win_x64_vs2017": {
			"libpath":	[
				"lib"
			],
			"water_lib/lib": [
				"element_base.lib",
				"water_lib.lib"
			],
			"air_lib/lib": [
				"element_base.lib",
				"air_lib.lib"
			]
			...
		}
	...
}
```

### Third-Party Library Configuration File Attributes

The attributes below are the ones used in third-party library definition files.

****

| **Attribute** | **Type** | **Description** |
| --- | --- | --- |
| name | string/[string] | The third-party identifier's name. Whatever identifier you set here shows up all-caps in Lumberyard. Should the definition file declare several third-party identifiers, this name attribute holds a list of names. |
| source | string (aliasable) | The base directory that every library path in the configuration file is taken relative to. |
| description | string | A description for the third-party definition. |
| header_only | Boolean | A flag marking the file as a header-only library definition. |
| includes | [string] | Include paths, as a list, applied to any dependent project or module. |
| defines | [string] | Extra defines, as a list, applied to any dependent project or module. |
| engine_configs | Boolean | Set to `false`, it maps the library's `debug` configuration onto the `engine debug` configuration and maps `release` onto `profile`, `performance` and `release`. `false` is the default. Set to `true`, it takes custom rules per engine configuration. To target profile builds with particular libraries, for instance, give values for `libpath_profile` and `lib_profile`. And to copy specific binaries per configuration, reach for attributes such as `copy_extra_debug`, `copy_extra_profile`, and `copy_extra_performance`. |
| lib_required | Boolean | A flag telling the third-party configuration file parser whether it should confirm the declared static library files exist on disk. |
| shared_required | Boolean | A flag telling the third-party configuration file parser whether it should confirm the declared shared library files exist on disk. |
| suppress_warning | Boolean | A flag that switches off warnings about invalid third-party configurations. Setting it true is recommended for any library that is optional. |
| platform | { platform_def } | A dictionary of platform-specific settings (platform_def), keyed on the target platform name. |
| linkflags | [ string ] | Linker flags, as a list, handed to the linker. |
| libpath | [ string ] | Static-library search paths, as a list, added for the consumers of this library. They are taken relative to the location the source attribute gives. |
| lib | [ string ] | Full static-library file names (extensions included), as a list, added for the consumers of this library. Their existence is checked against the locations the libpath attribute names. |
| sharedlibpath | [ string ] | Paths, as a list, holding the shared libraries for this uselib definition. They are taken relative to the location the source attribute gives. |
| shared | [ string ] | The shared-library file names for this uselib definition, as a list. These get copied into the output directory of the consumer module's target. |
| importlibpath | [ string ] | Windows-based platforms only. Paths, as a list, holding import libraries for linking DLLs for this uselib definition. They are taken relative to the location the source attribute gives. |
| import | [ string ] | Windows-based platforms only. Import-library file names, as a list, standing for this uselib definition. The linker command uses these libraries. |
| frameworkpath | [ string ] | OSx-based platforms only. Framework paths, as a list, holding frameworks for this uselib definition. They are taken relative to the location the source attribute gives. |
| framework | [ string ] | OSx-based platforms only. Frameworks, as a list, standing for this uselib definition. |
| copy_extra | [ string ] | Extra files, as a list, copied from the source into the target directory where the executables that consume this uselib definition live. Each list item is a colon-delimited source-destination pair written <source>:<destination>. The <source> is the source directory holding the files, taken relative to the location the source attribute gives. The <destination> is the directory the files land in, taken relative to the consuming target executable's destination directory. |

### Special Reserved Words

The reserved words below carry special meaning in third-party library configuration files.

****

| **Reserved Word** | **Description** |
| --- | --- |
| @GEM@ | Alias that represents the base directory of the gem. This is used for third-party configurations that reside within the gem. |
| %LIBPATH(<libname>) | Specifies a macro that resolves to the full path of *<libname>*. *<libname>* must be defined within the scope of the platform for which the macro is used. For example, if there is a library called `libmath.lib` whose absolute path is `C:\libs`, `%LIBPATH(libmath.lib)` resolves to `C:\libs\libmath.lib`. This is useful for linker flags like `--force-load` *<libfullpath>* that can be added as a link flag parameter. In the following example, `libtomcrypt` requires a force load on its library through its linker flags. The definition that achieves this is as follows: ... "linkflags": [ "-force_load", "%LIBPATH(libtomcrypt.a)" ] |

## Using Uber Files

### Using Uber Files

By rolling several C and CPP files into one compilation unit, uber files cut down the input/output toll on compile time and help bring build times down.

Code that goes into uber files has to honor these coding standards:
+ No global statics in the global namespace
+ No global 'using namespace' declarations

Waf compile jobs draw files from the *.waf_files lists. Those files follow this format:

```
{
  "<uber_file>": {
    "<source_filter_name>": [
      "file1.h",
      "file1.cpp"
    ]
  }
}
```

Valid values for `<uber_file>` are:
+ **none** – Files listed here are barred from uber files. If your module is to use precompiled headers, list them here.
+ **auto** – Files listed here get merged by Waf into modules tuned for compile time. Files merged this way are ordered by absolute path first, then joined until the file-size path is hit. For the same set of input files and the same size limit, the resulting combination has to come out deterministic.

File size limits change with the kind of compilation:
  + 200K – Suggested for compiling remotely using Incredibuild
  + 300K – Default setting and suggested for compiling locally using an SSD
  + 400-500K – Suggested for compiling using an HDD

Set the file size either by updating the **uber_file_size** value in the `user_settings` file or by running this command: `--uber-file-size`
+ **somefilename.cpp** – Files listed here are merged into `somefilename.cpp`. That is handy when only certain files can be combined together or when you want to group platform-specific code.

Most waf_files lists ought to carry one `none` section holding the precompiled header and one `auto` section holding everything else.

### Configuring Waf

For compile times that are as good as possible, apply the following:
+ **use_uber_files** = `True`
+ **max_parallel_link** = `4`
+ **use_incredibuild** = `True`
+ **incredibuild_max_cores** = `128`
