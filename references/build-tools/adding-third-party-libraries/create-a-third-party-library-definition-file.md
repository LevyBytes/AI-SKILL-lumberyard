# Adding Third\-Party Libraries: Step 2. Create a Third-Party Library Definition File

<a id="source-step-2-create-a-third-party-library-definition-file"></a>

Write a `.json` definition file for the third-party library. Building on the directory layout from the previous step, the third-party definition file `superlibrary.json` reads like this:

```
{
    "name": "SUPERLIBRARY",
    "source": "@GEM@/External/SuperLibrary",
    "description": "My Super Library",
    "includes": [
        "Include"
    ],
    "defines": [],
    "lib_required": "True",
    "platform": {
        "win_x64_vs2017": {
            "libpath": [
                "lib/win32"
            ],
            "lib": [
                "superlibrary.lib"
            ]
        },
        "win_x64_vs2019": "@win_x64_vs2017",
        "darwin_x64": {
            "libpath": [
                "lib/osx"
            ],
            "lib": [
                "superlibrary.a"
            ]
        }
    }
}
```

**Note**
An alias called `@GEM@` lives in the `source` key. That `@GEM@` alias stands for the root path of the current gem. The `source` key marks the base of the third-party library directory, against which the other paths from keys such as `includes` and `libpath` are resolved.
The `platform` key sections lay out where the platform-specific library files sit, keyed by the library identifier.

For more information, see [Creating Third-Party Library Configuration Files for Waf](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-third-party-library-configurations.md).


Prerequisites: [owning Adding Third\-Party Libraries context](determine-the-location-of-the-third-party-library.md).
