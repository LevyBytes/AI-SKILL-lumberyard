# Waf Branch Spec \(waf\_branch\_spec\.py\)

<a id="source-waf-branch-spec-waf-branch-spec-py-waf-file-lists-waf-files-waf-projects-file-project-json-waf-spec-files-json-"></a> <a id="source-overview"></a> <a id="source-waf-branch-spec-waf_branch_specpy"></a> <a id="source-waf-branch-spec-waf_branch_specpy-1"></a>

At the very top of the Waf build system's configuration hierarchy sits `waf_branch_spec.py`. It declares the operating systems and configurations made available to every project and spec.

What follows is a sample `waf_branch_spec.py` file; the per-value explanatory comments have been pulled out and expanded in the table after it:

```
##############################
# Global constants
##############################
BINTEMP_FOLDER = 'BinTemp'
WAF_FILE_GLOB_WARNING_THRESHOLD = 1000
CACHE_FOLDER = 'Cache'

LMBR_WAF_VERSION_TAG = "9AC1223C-C4C9-4F7B-87E8-C06BC2343C6E"

ADDITIONAL_COPYRIGHT_TABLE = {
}

ADDITIONAL_WAF_MODULES = {
}

ADDITIONAL_SEARCH_PATHS = [
]
##############################
```

These are the global values that the waf_branch_spec.py file controls:

**Global values**

| Value | Description |
| --- | --- |
| `ADDITIONAL_COPYRIGHT_TABLE` | (Optional) Stamp a company name and copyright into the generated binaries by adding a name-value pair here. Example: `ADDITIONAL_COPYRIGHT_TABLE` = { 'MyCompany' : 'Copyright (c) MyCompany' } You also have to put 'copyright_org' into either your `project.json` or your wscript module definition file. Project.json example: "copyright_org": "MyCompany" Wscript module example: bld.CryEngineModule( ... copyright_org = 'MyCompany' ... ) |
| `ADDITIONAL_SEARCH_PATHS` | (Optional) Hand the WAF build extra paths to search. Aliases like @ENGINE@ and @PROJECT@ stand in for the engine and project roots. |
| `ADDITIONAL_WAF_MODULES` | (Optional) Give a table of further modules for WAF to load. Its format is `'Key' : [ 'Module list' ]`, where `key` is the directory path for a set of WAF modules and `module list` names the WAF python modules to load into the build system, comma-separated and relative to the directory the key points at. Example: `ADDITIONAL_WAF_MODULES` = { 'Tools/Build/custom_build' : [ 'custom_a.py', 'custom_b.py:win32' ] } Here 'custom_a.py' loads on every platform while 'custom_b.py' loads on win32 platforms alone. Keep in mind that the methods the modules expose have to carry the right decorators, since they're typically invoked by command context rather than through ordinary python imports. |
| `BINTEMP_FOLDER` | The subfolder beneath the project base where WAF keeps all its intermediate and temporary files. |
| `LMBR_WAF_VERSION_TAG` | A version stamp (GUID) for lmbrwaf that flags when bintemp has to be cleaned. Bump this number only when a change in WAF handling makes it impossible to track stale intermediate files left by the WAF change. Set it to None to skip the bintemp cleaning check. Treat changing it as a last resort: when WAF changes don't touch how intermediate or generated files are produced or tracked, there's no reason to wipe BinTemp |
| `WAF_FILE_GLOB_WARNING_THRESHOLD` | Sets, as a file count, the warning threshold reached during waf_file [globbing](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-files-filelist.md#waf-files-filelist-file-globbing). |
