# Using the File Tagging System to Include or Exclude Assets

<a id="source-using-the-file-tagging-system-to-include-or-exclude-assets-migrating-a-game-project-to-the-asset-bundler-using-the-missing-dependency-scanner"></a> <a id="source-overview"></a> <a id="source-using-the-file-tagging-system-to-include-or-exclude-assets"></a> <a id="source-using-the-file-tagging-system-to-include-or-exclude-assets-1"></a> <a id="source-creating-file-tag-rules"></a> <a id="source-using-the-filetag-api"></a>

Starting with Lumberyard v1.22, a file tagging system lets you include or exclude files at the various stages of processing. The system relies on file tag rules that select files matching specified patterns, and each rule has file tags attached that act as keys in file tag queries. This works through the Lumberyard FileTag API. You can author your own custom file tag rules with the Lumberyard Asset Editor. It pays off any time you need extra control over which files are kept or dropped during a processing step — as part of asset bundling, for example, it's useful for clearing out the "false positives" the **Missing Dependency Scanner** surfaces.

**Topics**
+ [Creating File Tag Rules](using-the-file-tagging-system-to-include-or-exclude-assets.md)
+ [Using the FileTag API](using-the-file-tagging-system-to-include-or-exclude-assets.md)

### Creating File Tag Rules

Reach for the Lumberyard Asset Editor to attach custom file tag rules to either `exclude.filetag` or `include.filetag`, the choice depending on whether you're excluding or including asset files. Both `.filetag` files live in the `dev\Engine` directory. Every file tag rule has two required parts:
+ A **File Pattern** that defines which files match the rule. The supported pattern kinds are:
  + **Exact** (for example, `readme.txt`)
  + **Wildcard** (for example, `*.cfxb`)
  + **Regex** (for example, `.*/gems?/?.*/gem.json`)
+ One or more **File Tags**, used by Lumberyard or by your own code as keys pointing back at the file pattern matching this rule defines.

The **Comment** field is there for recording extra detail about a file tag rule — to document how it's used, for instance.

**Note**
A handful of file tags carry designated meanings inside Lumberyard. Various tools may insist on specific tags, such as `editoronly` and `shader`. The full roster of commonly used tags sits in the `FileTagsIndex` enum in `dev\Code\Framework\AzFramework\AzFramework\FileTag\FileTag.h`.

**How to Create a File Tag Rule**

1. From Lumberyard Editor's **Tools** menu, open the **Asset Editor**.

1. Through **File**, **Open**, pick either `exclude.filetag` or `include.filetag` out of the `Engine` directory.

1. Expand **Definition**, locate the line labeled **File Tag Map**, and press the '**+**' button to add a child element.
Illustration: Start a new file tag rule by adding a new element to the File Tag Map. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-file-tagging.md)).

1. Type the file matching pattern you want into the **New Key** field.
Illustration: Specify the desired file matching pattern. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-file-tagging.md)).

1. From the list, open your new file pattern key and pick the **File Pattern** type that fits.

1. Attach one or more **File Tags** to your new file pattern.
Illustration: Complete the new file tag rule by selecting a File Pattern type and entering one or more File Tags. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-file-tagging.md)).

1. Use **File**, **Save** to persist your new file tag rule.

### Using the FileTag API

When you'd rather code your own logic for deciding whether to include or exclude files, the C++ FileTag API is available. The example below uses the file tagging system to skip files matching the patterns tied to the `ignore` and `shader` tags.

```
   bool IsIgnored(const char* szPath)
   {
       using namespace AzFramework::FileTag;
       AZStd::vector<AZStd::string> tags{ "ignore", "shader" };
       
       bool shouldIgnore = false;
       QueryFileTagsEventBus::EventResult(shouldIgnore, FileTagType::exclude, &QueryFileTagsEventBus::Events::Match, szPath, tags);
       
       return shouldIgnore;
   }
```

**Note**
Notice that the example above queries the `QueryFileTagsEventBus` on the ID `FileTagType::exclude`. That implies the query draws on the file tagging rules laid out in the `exclude.filetag` file.

The FileTag API lives in the `dev\Code\Framework\AzFramework\AzFramework\FileTag` directory. There, `FileTag.h` declares the `Match` method the earlier example used. Other methods sit alongside it — `GetTags` among them — that you can build more complex logic around. You may also find the `excludeFileComponent` helper class, in `FileTagComponent.h`, worth using: this component class loads the default exclusion file for you, pins the file tag type to `FileTagType::exclude`, and connects to the `QueryFileTagsEventBus` when it activates.
