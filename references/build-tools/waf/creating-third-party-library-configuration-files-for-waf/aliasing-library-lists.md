# Creating Third\-Party Library Configuration Files for Waf

<a id="source-aliasing-library-lists"></a> <a id="source-aliasing-platform-declarations"></a> <a id="source-aliasing-paths"></a> <a id="source-creating-entries-for-multiple-related-libraries"></a>

You may find the same library list is required across different platform sections of the configuration file. Rather than repeat it, define a list alias that expands into a list of other values. This comes in handy when several shared libraries import libraries whose names are identical.

Define an alias in the configuration file's `aliases` node, which sits under the root node. Add the alias name to the `aliases` node, then list under that name the strings the alias stands for.

In the example below, the `all_foo_lib_names` alias stands for the libraries `foo_library_A` through `foo_library_D`. The library names have to carry no prefixes and no extensions.

**Note**
On some platforms the file-name-to-library-name convention differs. Linux-based libraries, for example, prefix the file name with `lib`, whereas Windows-based ones do not.

Within the `platform` section, the `import`, `shared`, and `pdb` shared-library definitions build their entries with the `${`*&lt;ALIAS&gt;*`}` notation, where *&lt;ALIAS&gt;* is the alias name defined back in the `aliases` section.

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
+ `@GEM@` – Valid only for gem-defined third-party libraries, this alias points at the base path of the gem the third-party library is defined from. For details on placing third-party libraries in gems, see [Adding Third-Party Libraries](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-adding-third-party-libraries.md).

### Creating Entries for Multiple Related Libraries

It may be that your project holds several libraries under one shared root source directory that are related yet serve separate purposes. This section covers how your configuration files can deal with those trickier cases while still letting you benefit from the `uselib` mechanism.


Prerequisites: [owning command, object or section context](key-features.md).
