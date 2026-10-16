# Waf File Lists \(\*\.waf\_files\): File Globbing, Custom Globbing Rules, Globbing at Configure Time and Build Time, Enabling Build Time Globbing

<a id="source-file-globbing"></a> <a id="source-custom-globbing-rules"></a> <a id="source-globbing-at-configure-time-and-build-time"></a> <a id="source-enabling-build-time-globbing"></a>

Source-file definitions accept a limited form of [ant pattern-based file matching], commonly called "globbing." It lets you collect related files by extension rather than naming each one. Switch globbing on by writing a globbing pattern in place of a file path in the source file. Some globbing examples follow.

```
{
    "none": {
        "Root": [
            "*.cpp"
        ],
        "Single": [
            "Single/*.cpp"
        ],
        "Nested": [
            "Nested/**/*.cpp"
        ]
    }
    ...
}
```

The example demonstrates these globbing patterns:

****

| Globbing Pattern | Description |
| --- | --- |
| *.cpp | Add all files with the .cpp extension in the current directory only. |
| Single/*.cpp | Add all files with the .cpp extension in the Source directory only. |
| Nested/**/*.cpp | Recursively add all files with the .cpp extension in the Source directory. |

### Custom Globbing Rules

Custom globbing rules are possible by handing the glob search a dictionary. The dictionary below, for instance, pulls in every file in the directory apart from those ending in `.res`:

```
{
    "none": {
        "Root": [
            {
                "pattern" : "**/*.*",
                "excl" : "*.res"
            }
        ]
    }
}
```

Dictionary specifications support the following keys:
+ **pattern** – (Required) The globbing pattern to apply to the search.
+ **excl** – An exclusion pattern to filter out of the results.
+ **maxdepth** – For a recursive search, limit the depth of the search.
+ **ignorecase** – Ignore case when using the globbing pattern.

### Globbing at Configure Time and Build Time

Since globbing costs a lot, running it across large file sets is discouraged. It can run either at configure time alone or at both configure and build time. Restricting it to configure time gives better build performance: the glob result captured during the last configure is reused. The trade-off is that newly added or removed files go unnoticed until the next configure. Running it at both configure and build time catches every file addition and removal on each build, but it is costly.

#### Enabling Build Time Globbing

Toggle build-time globbing on or off by setting the `enable_dynamic_file_globbing` attribute in the `user_settings.options` file to `True` or `False`, as shown below:

```
enable_dynamic_file_globbing = False
```


Prerequisites: [owning command, object or section context](file-structure.md).
