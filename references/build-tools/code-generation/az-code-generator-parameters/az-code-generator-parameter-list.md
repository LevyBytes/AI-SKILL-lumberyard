# AZ Code Generator Parameters: AZ Code Generator Parameter List

<a id="source-az-code-generator-parameter-list"></a>

Every AZ Code Generator parameter appears in the list below.

Usage: `AzCodeGenerator.exe [options]`

****

| Option | Category | Description |
| --- | --- | --- |
| -Clang | General | Uses the Clang compiler front end. |
| -clang-settings-file=&lt;string&gt; | Code parsing | The path to the file that contains Clang configuration settings. |
| -codegen-script=&lt;string&gt; | Python | The absolute path and file name of the code generation script to invoke. |
| -debug | General | Enables debug output. |
| -debug-buffer-size=&lt;uint&gt; | General | Buffers the last n characters of debug output until program termination. The default is 0, which specifies immediate print out. |
| -debug-only=&lt;debug string&gt; | General | Enables a specific type of debug output. |
| -define=&lt;string&gt; | Code parsing | Specifies a preprocessor definition. |
| -DelayedTemplateParsing | AST traversal | Consumes and stores template tokens for parsing at the end of the translation unit. |
| -EnableIncrementalProcessing | AST traversal | Enables incremental processing. |
| -force-include=&lt;string&gt; | Code parsing | List of headers to forcibly include in Clang parsing. |
| -help | General | Displays basic options in categorized format. |
| -help-hidden | General | Displays all available options in categorized format. |
| -help-list | General | Displays basic options in list format. |
| -help-list-hidden | General | Displays all available options in list format. |
| -include-path=&lt;string&gt; | Code parsing | The header includes the path. |
| -inclusion-filter=&lt;string&gt; | Code filtering | Specifies a wildcard filter so that files other than those specified by input-files are parsed by Clang into intermediate data. |
| -info-output-file=&lt;filename&gt; | General | File to which to append -stats output. |
| -input-file=&lt;string&gt; | Code parsing | (Required) Path to input file relative to the value of input-path. |
| -input-path=&lt;string&gt; | Code parsing | (Required) The absolute path to input folder. All input-file paths must be relative to this folder. |
| -intermediate-file=&lt;string&gt; | Code parsing | Path to a file that stores the JSON AST from Clang parsing. |
| -JSON | General | Uses raw JSON input for the front end. |
| -noscripts | General | Disables the running of code generation scripts. |
| -OnlyRunDiagnosticsOnMainFile | Clang compilation | Runs diagnostics (error and warning checking) only on the main file that is compiled. Ignores errors and warnings from all other files. |
| -output-path=&lt;string&gt; | Code parsing | (Required) The absolute path to the output folder. |
| -output-redirection | Output | Redirects output and error messages from Clang and Python internal utilities. Options: `=none` – No output redirection. Clang and Python output to `stdout` and `stderr`. `=null` – Redirect Clang and Python to null, effectively suppressing output. `=file` – Redirect Clang and Python to disk. Use `redirect-output-file` to specify the path. |
| -output-using-json | Output | Outputs using JSON objects instead of plain text. Use this option to ease parsing for calling applications. |
| -print-all-options | General | Prints all option values after command line parsing. |
| -print-options | General | Prints nondefault options after command line parsing. |
| -profile | General | Enables AZ Code Generator's internal profiler and emits timings for Clang parsing and script execution. |
| -python-debug-path=&lt;string&gt; | Python | Path to Python debug libraries and scripts for AzCodeGenerator.exe to use in debugging. |
| -python-home=&lt;string&gt; | Python | (Required) The equivalent of the PYTHONHOME environment variable, which is ignored. |
| -python-home-debug=&lt;string&gt; | Python | The equivalent of the debug Python PYTHONHOME environment variable, which is ignored. |
| -python-path=&lt;string&gt; | Python | The path to Python libraries and scripts for AzCodeGenerator.exe. |
| -redirect-output-file=&lt;string&gt; | Output | The file path for redirected output. Use in combination with the -output-redirection=file option. The default file name is output.log. |
| -resource-dir=&lt;string&gt; | Code parsing | The path to the resource directory for Clang. |
| -stats | General | Enables statistics output from program (available with asserts). Use the -info-output-file=&lt;filename&gt; option to specify the output file. |
| -SkipFunctionBodies | AST traversal | Does not traverse function bodies. |
| -SuppressDiagnostics | Clang compilation | Hides Clang compilation diagnostic information. |
| -SuppressErrorsAsWarnings | Clang compilation | Suppresses compilation errors during parsing by reporting them as warnings. |
| -SuppressIncludeNotFoundError | AST traversal | Suppresses #include not found errors. |
| -track-memory | General | Enables -time-passes memory tracking. Performance might be slow when this option is used. |
| -v | General | Outputs verbose debug information. |
| -version | General | Displays the version of AzCodeGenerator.exe. |
| -view-background | General | Executes the graph viewer in the background. This option creates a .tmp file that must be deleted manually. |


Prerequisites: [owning command, object or section context](waf-parameters.md).
