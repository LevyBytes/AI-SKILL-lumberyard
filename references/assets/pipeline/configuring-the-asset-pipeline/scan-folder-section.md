# Configuring the Asset Pipeline: ScanFolder Section, Exclude Section

<a id="source-scanfolder-section"></a> <a id="source-exclude-section"></a>

Use the `ScanFolder` section to point the Asset Processor at specific folders whose assets it should watch. In the example below, the Asset Processor is directed to watch the `Editor` folder.

```
[ScanFolder Editor]
watch=@ROOT@/Editor
output=editor
recursive=1
order=30000
```

Add as many scan folders as you like, but give each one a name of its own. Because the scan folders go into a hash table keyed on the name in the square brackets, the name following `ScanFolder` has to be unique.

The aliases `@root@` and `@gamename@` serve as placeholders that keep things portable across the machines of other people working on the same project.

To make a scan folder OS-specific, turn to the `include` and `exclude` keywords. Either keyword can hold platform tags and/or platform identifiers. Leave the keyword out and every enabled operating system is included by default.

These are the parameters of the `ScanFolder` section.

****

| Entry | Description |
| --- | --- |
| watch=&lt;foldername&gt; | Watch this specific folder for assets. |
| output=&lt;foldername&gt; | Put the contents of this watch folder into the subfolder of the @assets@ folder called &lt;foldername&gt;. |
| recursive=1 | Recurse into subfolders. |
| order=30000 | Declares a priority order. The lower the number, the more "important" a folder is. The game folder for your project is always considered 0, the most important.  The `order` parameter affects only assets with the same name. For example, suppose you have an asset called `MyTexture.TIF` in two separate scan folders. If both asset files map to the same output file, then the asset file with the lower order number overrides the one with the higher. |
| include=&lt;comma-separated platform tags or identifiers&gt; | Contains the list of platforms or platform tags to include for the scan folder. Only enabled platforms are included. If you include a disabled platform, it will not be considered for the scan folder. |
| exclude==&lt;comma separated platform tags or identifiers&gt; | Contains the list of platforms or platform tags to exclude for the scan folder. |

**Notes**
+ Most of the time, naming an output folder isn't necessary. The output folder maps source folders onto subfolders of the cache. As a rule, folders holding assets drop straight into the cache, no subfolder needed.
+ A missing scan folder isn't treated as an error. That's deliberate, since it lets you keep optional asset folders around — handy for test cases, say.
+ Pulling folders out of the `ScanFolder` sections drops their corresponding assets from the cache. Where those assets had been overriding others, the overridden assets come back and once again become the primary assets.

### Exclude Section

Use the `Exclude` section to register file-path patterns the system should skip. As elsewhere in the `.ini` file, every backslash needs a leading backslash to escape it from `.ini` processing.

The example below leaves out alembic compression templates along with temporary animation-compression files.

```
[Exclude AlembicCompressionTemplates]
pattern=.*Presets\\/GeomCache\\/.*

[Exclude TmpAnimationCompression]
pattern=.*Editor\\/Tmp\\/AnimationCompression\\/.*
```

**Notes**
+ These regular expressions are standard `STD::regex` in extended form, and the usual `STD::regex` rules govern them.
+ Input paths always come through as absolute paths. To avoid filtering on the absolute path, lead your regular expressions with `.*`, the way the example does.
+ Any new exclude rules you add need their own unique name. The exact name is immaterial as long as no two collide.


Prerequisites: [owning Configuring the Asset Pipeline context](platforms-section.md).
