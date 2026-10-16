# Waf File System: Waf File System

<a id="source-waf-file-system"></a> <a id="source-waf-file-system-1"></a>

Global configurations and project specs sit in the `_WAF_` directory at the project root. Settings for three particular build systems are split across three subfolders: `android`, `apple`, and `msbuild`. The specs that are defined reside in the `specs` directory.

Beyond what the `_WAF_` directory holds, more Waf settings appear in the root directory's `waf_branch_spec.py` file. Edit that file when you need to add support for further platforms or configurations.

Files in the Waf build file system fall into three categories:
+ Waf Module files (wscript)
+ Waf file list (*.waf_files)
+ Project and compilation files such as *.h, *.cpp, and so on

**Topics**
+ [Waf File Lists (*.waf_files)](waf-file-lists-waf-files/file-structure.md)
+ [Waf Branch Spec (waf_branch_spec.py)](waf-branch-spec-waf-branch-spec-py.md)
+ [Waf Projects File (project.json)](waf-projects-file-project-json.md)
+ [Waf Spec Files (*.json)](waf-spec-files-json.md)
+ [Waf Module Files (wscript)](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-files-module-files-wscript.md)
+ [Waf User Options and Settings](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-user-options-and-settings.md)
