# Creating Third\-Party Library Configuration Files for Waf: Build Configuration Filtering, Specifying Multiple Identifiers

<a id="source-build-configuration-filtering"></a> <a id="source-specifying-multiple-identifiers"></a>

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


Prerequisites: [owning command, object or section context](key-features.md).
