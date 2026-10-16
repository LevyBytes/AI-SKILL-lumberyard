# Creating Third\-Party Library Configuration Files for Waf: Third-Party Library Configuration File Attributes, Special Reserved Words

<a id="source-third-party-library-configuration-file-attributes"></a> <a id="source-special-reserved-words"></a>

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
| copy_extra | [ string ] | Extra files, as a list, copied from the source into the target directory where the executables that consume this uselib definition live. Each list item is a colon-delimited source-destination pair written <source>:&lt;destination&gt;. The <source> is the source directory holding the files, taken relative to the location the source attribute gives. The &lt;destination&gt; is the directory the files land in, taken relative to the consuming target executable's destination directory. |

### Special Reserved Words

The reserved words below carry special meaning in third-party library configuration files.

****

| **Reserved Word** | **Description** |
| --- | --- |
| @GEM@ | Alias that represents the base directory of the gem. This is used for third-party configurations that reside within the gem. |
| %LIBPATH(&lt;libname&gt;) | Specifies a macro that resolves to the full path of *&lt;libname&gt;*. *&lt;libname&gt;* must be defined within the scope of the platform for which the macro is used. For example, if there is a library called `libmath.lib` whose absolute path is `C:\libs`, `%LIBPATH(libmath.lib)` resolves to `C:\libs\libmath.lib`. This is useful for linker flags like `--force-load` *&lt;libfullpath&gt;* that can be added as a link flag parameter. In the following example, `libtomcrypt` requires a force load on its library through its linker flags. The definition that achieves this is as follows: ... "linkflags": [ "-force_load", "%LIBPATH(libtomcrypt.a)" ] |


Prerequisites: [owning command, object or section context](key-features.md).
