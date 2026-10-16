# AZ Code Generator Parameters

<a id="source-az-code-generator-parameters-setting-up-pycharm-for-debugging-waf-debugging-the-az-code-generator-utility-waf-debugging-with-az-code-generator-"></a> <a id="source-overview"></a> <a id="source-az-code-generator-parameters"></a> <a id="source-az-code-generator-parameters-1"></a> <a id="source-waf-parameters"></a> <a id="source-clang-compilation-parameters"></a> <a id="source-intermediate-data"></a> <a id="source-front-end"></a>

****

| --- |
| AZ Code Generator is in preview release and is subject to change. |

For best results, hand AZ Code Generator's options to the Waf build system. You can, alternatively, specify the parameters for `AzCodeGenerator.exe` straight on the command line.

**Topics**
+ [Waf Parameters](waf-parameters.md)
+ [Clang Compilation Parameters](waf-parameters.md)
+ [Intermediate Data](waf-parameters.md)
+ [Front End](waf-parameters.md)
+ [AZ Code Generator Parameter List](az-code-generator-parameter-list.md)

### Waf Parameters

The Waf integration specifies most of AZ Code Generator's parameters for you. Things like input, output, and include paths get detected and forwarded on their own. The remaining AZ Code Generator parameters govern how it handles the source code input and the intermediate data it builds.

Put any of these in the `arguments` section of the `az_code_gen` pass over in the `wscript` file.

### Clang Compilation Parameters

The `AzCodeGenerator.exe` parameters below pertain to Clang compilation.

****

| Parameter | Description |
| --- | --- |
| -SuppressIncludeNotFoundError | Silences unknown #include statements at compile time. |
| -OnlyRunDiagnosticsOnMainFile | Disregards build warnings and errors on every file but the main one named for compilation. |
| -SuppressDiagnostics | Disregards build warnings and errors across all files. |
| -SuppressErrorsAsWarnings | Downgrades build errors to warnings, letting Clang finish even when errors exist. |

### Intermediate Data

To have the intermediate JSON data carry information about code beyond the input file, reach for the option below.

```
-inclusion-filter=<wildcard filter for files to allow>
```

### Front End

Choose your front end by passing either the `-Clang` (the default) or `-JSON` option.
