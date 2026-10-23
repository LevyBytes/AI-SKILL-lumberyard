# Gem Structure: Gem JSON metadata, modules and versioned dependency fields



**GemFormatVersion**
A version number marking how the gem is built (its folder structure and semantics) and which Lumberyard versions it works with. Creating a gem in the Project Configurator sets this number for you automatically.
+ Lumberyard 1.11 and later – Gems have a default value of `4` for the `GemFormatVersion` field.
+ Lumberyard 1.5 to 1.10 – Gems have a default value of `3` for the `GemFormatVersion` field. The gems that are included with Lumberyard are AZ modules.
+ Lumberyard 1.4 and earlier – Gems have a default value of `2` for the `GemFormatVersion` field.

**Uuid**
The unique ID for the gem.

**Name**
The gem's name.

**DisplayName**
The gem's friendly name as shown in the Project Configurator.

**Summary**
A brief description of the gem.

**Tags**
A list of tags characterizing the gem.

**EditorTargets**
A list of extra Waf targets to build — handy for targets declared in the `wscript`, such as editor plugins that ship alongside gems.

**LumberyardVersion**
Which Lumberyard version to target. The value may take either of these forms:
+ An array of strings (for example, `["~>1.2.345.6789", "~>1.1.1", ">= 1.0"]`).
+ A single constraint string (for example, `"==1.2.3"`).

For more examples of acceptable version specifiers, see the list under [Dependencies](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-structure.md#dependencies).

**Version**
The gem's API version, which should conform to the [Semantic Versioning] specification.

**IconPath**
The path from the gem directory to its display icon. That icon may be a `.jpg`, `.png`, or `.gif` file, and 160 x 90 px is the recommended size.

**Modules**
The code product the gem turns out. Every module entry can carry these fields:
+ **Type** – Type of module that is defined. See [Module Types](module-types.md).
+ **Name** – Name of the module. You use this name when you refer to the module, and in the module's output file name.
+ **Extends** – Module to use as a base. The value can be only `"GameModule"` and you can use this field only for the following module types:
  + `EditorModule`
  + `Builder`

If the module does not have a name, specify `"GameModule"`.

When unspecified, the module inherits the fields below from the parent module's build settings. Set any of them yourself and your value overrides the parent's:
  + `file_list`
  + `platforms`
  + `configurations`
  + `defines`
  + `includes`
  + `features`
  + `lib`
  + `libpath`
  + `use`
  + `uselib`

**Dependencies**  
The UUIDs and versions of the other gems this gem relies on. Every acceptable version specifier pairs an operator with a version number. Consider these examples:

| Specifier | Minimum | Maximum |
| --- | --- | --- |
| `== 1.2.3` | 1.2.3 | 1.2.3 |
| `>= 1.2.3` | 1.2.3 | None |
| `<= 1.2.3` | None | 1.2.3 |
| `> 2.0.0` | 2.0.0 (exclusive) | None |
| `< 2.0.0` | None | 2.0.0 (exclusive) |
| `~> 1.2.3` | 1.2.3 | 1.3.0 (exclusive) |
| `~> 1.2` | 1.2.0 | 2.0.0 (exclusive) |
| `*` | Any version | Any version; avoid it, because it overrides every other constraint |

The fields that follow pertain to `GemFormatVersion` 3 and earlier:

**EditorModule**
Sets whether the gem turns out a module that Lumberyard Editor loads.

**LinkType**
Sets how other gems and game projects are meant to link against this gem:
+ `Static` – Does not produce a `.dll` file and does not link.
+ `Dynamic` – Produces a `.dll` file and links all dependent projects against the `.dll` file using an import library.
+ `NoCode` – Does not produce a `.dll` or `.lib` file. The gem contains assets but not code. You can add a gem with the `NoCode` value to a game project without rebuilding.


Prerequisites: [owning Gem Structure context](gem-assets.md).
