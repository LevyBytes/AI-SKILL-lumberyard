# Az Code Generator Parameters, Setting Up Pycharm For Debugging Waf, Debugging The Az Code Generator Utility, Waf Debugging With Az Code Generator ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: AZ Code Generator Parameters; Setting Up PyCharm for Debugging Waf; Debugging the AZ Code Generator Utility; Waf Debugging with AZ Code Generator; AZ Code Generator Integration with Waf.

## AZ Code Generator Parameters

### AZ Code Generator Parameters

****

| --- |
| AZ Code Generator is in preview release and is subject to change. |

For best results, hand AZ Code Generator's options to the Waf build system. You can, alternatively, specify the parameters for `AzCodeGenerator.exe` straight on the command line.

**Topics**
+ [Waf Parameters](#az-code-gen-parameters-waf)
+ [Clang Compilation Parameters](#az-code-gen-parameters-clang-compilation)
+ [Intermediate Data](#az-code-gen-parameters-intermediate-data)
+ [Front End](#az-code-gen-parameters-front-end)
+ [AZ Code Generator Parameter List](#az-code-gen-parameters-list)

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

### AZ Code Generator Parameter List

Every AZ Code Generator parameter appears in the list below.

Usage: `AzCodeGenerator.exe [options]`

****

| Option | Category | Description |
| --- | --- | --- |
| -Clang | General | Uses the Clang compiler front end. |
| -clang-settings-file=<string> | Code parsing | The path to the file that contains Clang configuration settings. |
| -codegen-script=<string> | Python | The absolute path and file name of the code generation script to invoke. |
| -debug | General | Enables debug output. |
| -debug-buffer-size=<uint> | General | Buffers the last n characters of debug output until program termination. The default is 0, which specifies immediate print out. |
| -debug-only=<debug string> | General | Enables a specific type of debug output. |
| -define=<string> | Code parsing | Specifies a preprocessor definition. |
| -DelayedTemplateParsing | AST traversal | Consumes and stores template tokens for parsing at the end of the translation unit. |
| -EnableIncrementalProcessing | AST traversal | Enables incremental processing. |
| -force-include=<string> | Code parsing | List of headers to forcibly include in Clang parsing. |
| -help | General | Displays basic options in categorized format. |
| -help-hidden | General | Displays all available options in categorized format. |
| -help-list | General | Displays basic options in list format. |
| -help-list-hidden | General | Displays all available options in list format. |
| -include-path=<string> | Code parsing | The header includes the path. |
| -inclusion-filter=<string> | Code filtering | Specifies a wildcard filter so that files other than those specified by input-files are parsed by Clang into intermediate data. |
| -info-output-file=<filename> | General | File to which to append -stats output. |
| -input-file=<string> | Code parsing | (Required) Path to input file relative to the value of input-path. |
| -input-path=<string> | Code parsing | (Required) The absolute path to input folder. All input-file paths must be relative to this folder. |
| -intermediate-file=<string> | Code parsing | Path to a file that stores the JSON AST from Clang parsing. |
| -JSON | General | Uses raw JSON input for the front end. |
| -noscripts | General | Disables the running of code generation scripts. |
| -OnlyRunDiagnosticsOnMainFile | Clang compilation | Runs diagnostics (error and warning checking) only on the main file that is compiled. Ignores errors and warnings from all other files. |
| -output-path=<string> | Code parsing | (Required) The absolute path to the output folder. |
| -output-redirection | Output | Redirects output and error messages from Clang and Python internal utilities. Options: `=none` – No output redirection. Clang and Python output to `stdout` and `stderr`. `=null` – Redirect Clang and Python to null, effectively suppressing output. `=file` – Redirect Clang and Python to disk. Use `redirect-output-file` to specify the path. |
| -output-using-json | Output | Outputs using JSON objects instead of plain text. Use this option to ease parsing for calling applications. |
| -print-all-options | General | Prints all option values after command line parsing. |
| -print-options | General | Prints nondefault options after command line parsing. |
| -profile | General | Enables AZ Code Generator's internal profiler and emits timings for Clang parsing and script execution. |
| -python-debug-path=<string> | Python | Path to Python debug libraries and scripts for AzCodeGenerator.exe to use in debugging. |
| -python-home=<string> | Python | (Required) The equivalent of the PYTHONHOME environment variable, which is ignored. |
| -python-home-debug=<string> | Python | The equivalent of the debug Python PYTHONHOME environment variable, which is ignored. |
| -python-path=<string> | Python | The path to Python libraries and scripts for AzCodeGenerator.exe. |
| -redirect-output-file=<string> | Output | The file path for redirected output. Use in combination with the -output-redirection=file option. The default file name is output.log. |
| -resource-dir=<string> | Code parsing | The path to the resource directory for Clang. |
| -stats | General | Enables statistics output from program (available with asserts). Use the -info-output-file=<filename> option to specify the output file. |
| -SkipFunctionBodies | AST traversal | Does not traverse function bodies. |
| -SuppressDiagnostics | Clang compilation | Hides Clang compilation diagnostic information. |
| -SuppressErrorsAsWarnings | Clang compilation | Suppresses compilation errors during parsing by reporting them as warnings. |
| -SuppressIncludeNotFoundError | AST traversal | Suppresses #include not found errors. |
| -track-memory | General | Enables -time-passes memory tracking. Performance might be slow when this option is used. |
| -v | General | Outputs verbose debug information. |
| -version | General | Displays the version of AzCodeGenerator.exe. |
| -view-background | General | Executes the graph viewer in the background. This option creates a .tmp file that must be deleted manually. |

## Setting Up PyCharm for Debugging Waf

### Setting Up PyCharm for Debugging Waf

****

| --- |
| AZ Code Generator is in preview release and is subject to change. |

PyCharm is a Python integrated development environment, and its graphical debugger comes in handy for debugging Waf.

**To set up PyCharm and Waf for debugging**

1. Download [PyCharm Community Edition].

1. Launch PyCharm.

1. From the welcome screen, choose **Open Directory**.

1. Browse to the `lumberyard_version\dev` directory. A `wscript` file and a `waf_branch_spec.py` file should be sitting under this folder.

1. Set up the Python interpreter.

1. Choose **File**, **Settings**, **Project:dev**, **Project Interpreter** to bring up the project interpreter page.

1. On the right of the **Project Interpreter**, click the gear ![[Image NOT FOUND]] icon and choose **Add...**.
![[Screenshot displaying the gear icon to select.]]

1. Pick the **Existing environment** radio button, then click the ellipsis (**...**) icon just to the right of it.
![[GUI display of the "Existing environment" radio button and the ellipsis button to the right of the "Interpreter" field.]]

1. Browse to the folder that holds the `python` executable. You'll find that executable under the path `lumberyard_version\dev\Tools\Python\3.7.5\platform`, the exact path varying by your platform. Keep the Python executable file in the same folder as the project, or running Waf may give you trouble.
![[Window displaying the full directory tree and location of python.exe on Windows.]]

1. Set up a debugging profile for Waf.

1. To configure Waf for debugging, turn to the project explorer in the left pane.  If the project explorer isn't visible, press **Alt+1**).  Browse to the `\dev\Tools\Build\waf-<version>` node and expand it. Inside that node you should find a file called `lmbr_waf`.
![[The lmbr_waf file]]

1. Right-click **lmbr_waf** and choose **Create lmbr_waf**
**Note**
Hold on for the **Indexing...** operation to wrap up, since the option won't surface until it has. The bar along the bottom reports its status.
![[Create lmbr_waf]]

1. In the **Create Run/Debug Configuration** dialog, make sure these values are set correctly:
      + **Allow parallel run** should be left unselected.
      + **Parameters** holds the command that runs Waf for the run/debug session.
      + **Python Interpreter** ought to be set to the interpreter you picked earlier.
      + The **Working directory** has to be the `dev` directory.
![[Configure debugging]]

1. Set up `wscript` files as debuggable Python files. To define the build rules per project, Waf uses files named `wscript`. Loaded dynamically as Python modules, they can be debugged the same way you would debug any other module.

1. Choose **File**, **Settings**, **Editor**, **File Types**.

1. Pick **Python** under **Recognized File Types**. To the right of the **Registered patterns** section, click the **+** icon to add a new file type.
![[]]

1. Beneath **Registered Patterns**, click the green plus sign (**+**).

1. Within the **Add Wildcard** dialog box, type **wscript**.
![[Add wscript wildcard]]

1. Switch off **IncrediBuild**.

1. Open the `_WAF_/usersettings.options` file.

1. Confirm that `use_incredibuild = False`

1. (Optional) Turn on file outlining. Navigating source files gets easier with this feature.

To turn on file outlining, right-click the **Project** tab and choose **Show Members**.

## Debugging the AZ Code Generator Utility

### Debugging the AZ Code Generator Utility

****

| --- |
| AZ Code Generator is in preview release and is subject to change. |

While working with Waf and the AZ Code Generator utility, you may find yourself needing to [debug Waf Python scripts](az-code-gen-waf-debugging.md) and your [template drivers](az-cod-gen-template-driver-debugging.md). Stepping through the AZ Code Generator utility itself is possible too, though that's seldom required. To do so, use Visual Studio on Windows or Xcode on macOS.

**Topics**
+ [Prerequisites](#az-code-gen-utility-debugging-prerequisites)
+ [Debugging the AZ Code Generator Utility from the Waf build](#az-code-gen-utility-debugging-from-waf-build)
+ [Setting Visual Studio Debug Arguments](#az-code-gen-utility-debugging-visual-studio-arguments)
+ [Setting Xcode Debug Arguments](#az-code-gen-utility-debugging-xcode-arguments)

### Prerequisites

Which preliminary steps apply depends on which operating system you're running.

### Windows Debugging

Debugging AZ Code Generator through Visual Studio on Windows calls for first generating a Visual Studio HostTools solution (`.sln`) file.

**To generate a Visual Studio HostTools solution file**

1. From the `dev` folder, enter the command below.

```
   lmbr_waf.bat configure --enabled-game-projects= --specs-to-include-in-project-generation=host_tools --visual-studio-solution-name=HostTools
   ```

1. Inside Visual Studio, open `dev/Solutions/HostTools.sln`.

### macOS Debugging

Turning on Waf support for Xcode means generating an Xcode project, which the steps below walk through.

**To generate an Xcode project**

1.  Open `dev/_WAF_/specs/all.json`.

1.  For the moment, add `AzCodeGenerator` to `modules`.

1.  Regenerate the Xcode project by running `./lmbr_waf.sh configure`.

1.  Open `dev/Solutions/LumberyardSDK.xcodeproj`.

### Debugging the AZ Code Generator Utility from the Waf build

To step through the AZ Code Generator Utility from inside the Waf build, you first have to locate the arguments file Waf produces.

Waf writes an arguments file and feeds it to AZ Code Generator on the command line; every Waf command line parameter for AZ Code Generator lives inside that file. The file comes in handy when you're debugging a particular Waf invocation of AZ Code Generator. To surface the arguments file you're after to Waf, tack `--zones=az_code_gen` onto the Waf command line.

### Setting Visual Studio Debug Arguments

To wire up debugging of AZ Code Generator from Visual Studio, work through the steps below.

**To debug AZ Code Generator from Visual Studio**

1. Work through the Windows debugging setup described in [Prerequisites](#az-code-gen-utility-debugging-prerequisites).

1.  Over in the **Visual Studio Solution Explorer**, give **AzCodeGenerator** a right-click and pick **Properties**.

1.  Under **Debugging**, paste whatever path leads to your arguments file into **Command Arguments**.

1.  Close the **Property** window by clicking **OK**.

1.  Right-click **AzCodeGenerator**, then click **Set as StartUp Project**.

1.  Launch the debugger by pressing **F5**.

### Setting Xcode Debug Arguments

To wire up debugging of AZ Code Generator from Xcode, work through the steps below.

**To debug AZ Code Generator from Xcode**

1.  Work through the macOS debugging setup described in [Prerequisites](#az-code-gen-utility-debugging-prerequisites).

1.  Within Xcode, from the **Product**, **Scheme** menu, pick **AzCodeGenerator**.

1.  Down at the bottom of the **Product**, **Scheme** menu, pick **Edit Scheme**.

1.  Beneath **Arguments, **add a fresh entry under **Arguments Passed On Launch** holding your debug arguments.

1.  Beneath **Info**, from the **Executable** drop down, pick **Other**.

1.  Browse to the directory `dev/BinMac64.Debug/azcg/AzCodeGenerator`.

1.  Click **Choose**.

1.  **Close** the scheme editor.

1.  Pick **Product, Run** to launch the debugger.

## Waf Debugging with AZ Code Generator

### Waf Debugging with AZ Code Generator

****

| --- |
| AZ Code Generator is in preview release and is subject to change. |

The integration output of Waf's Python scripts can be stepped through with PyCharm and a handful of well-placed debugging entry points. For background on Waf integration itself, see [AZ Code Generator Integration with Waf ](az-code-gen-waf-integration.md).

**Topics**
+ [Prerequisites ](#az-code-gen-waf-debugging-prerequisites)
+ [Identifying and Configuring Debug Output](#az-code-gen-waf-debugging-configuring-output)
+ [Setting Up PyCharm for Debugging Waf](az-code-gen-pycharm.md)

### Prerequisites

To begin, follow the [Setting Up PyCharm for Debugging Waf ](az-code-gen-pycharm.md) instructions. Until the PyCharm debugger is set up to debug `lmbr_waf`, you can't go any further.

### Identifying and Configuring Debug Output

Every bit of AZ Code Generator Waf integration output carries an `az_code_gen` prefix. For extra output spanning both task creation and task execution, append `--zones=az_code_gen` to the Waf command line. That surfaces the commands invoking AZ Code Generator, which is handy when debugging the AZ Code Generator utility itself. For more, see [Debugging the AZ Code Generator Utility](az-code-gen-utility-debugging.md).

### Debugging Wscript Configuration

When chasing most configuration problems, your best move is to drop a breakpoint into the `create_code_generator_tasks` method in `dev\Tools\Build\waf-<version>\lmbrwaflib\az_code_generator.py` . Every `wscript` file that uses the `az_code_gen` feature ends up calling this method. It reads the supplied passes directly and spins up an `az_code_gen` task for each input file within each pass.

### Debugging `az_code_gen` Task Creation

Creating `az_code_gen` tasks falls to the `create_az_code_generator_task` feature. It pulls together most of the information and loads it into the task. So that it runs ahead of the other tasks, every task gets attached to the `az_code_gen_group` Waf task.

### Debugging az_code_gen Task Execution

Two spots matter during task execution: the `run` and `handle_code_generator_output` commands.

What `run` does is take whatever information is available and produce a Clang-style arguments file marked with the `@` symbol. That arguments file then goes to the AZ Code Generator utility on the command line.

`handle_code_generator_output` - AZ Code Generator hands back a JSON object carrying one or more entries, which `handle_code_generator_output` parses. Should the utility return an invalid, non-JSON response after hitting errors mid-execution, the Waf task surfaces the error message `No JSON-Object could be decoded`. To pin down which return value couldn't be handled, run the command on its own outside Waf.

## AZ Code Generator Integration with Waf

### AZ Code Generator Integration with Waf

****

| --- |
| AZ Code Generator is in preview release and is subject to change. |

Every Waf target can get at AZ Code Generator by way of the `az_code_gen` feature. The bulk of the Waf integration code sits in `dev\Tools\Build\waf-<version_number>\lmbrwaflib\az_code_generator.py`, which carries the `az_code_gen` feature that any `wscript` file is free to use.

What you have to provide at minimum is a list of the files to feed the code generator plus at least one template driver. The generator chews through that list one file at a time and fires off the templates the driver names. Files the driver produces are registered as dependencies of the build task. Those output files can also, if you want, be folded back into the C++ build for compilation. Each of their paths gets registered as an include path on its own — covering the build of the current target as well as the `export_header` entries.

**Topics**
+ [Basic Integration](#az-code-gen-waf-integration-basic)
+ [Advanced Integration](#az-code-gen-waf-integration-advanced)
+ [Input Files](#az-code-gen-waf-integration-input-files)
+ [Template Drivers](#az-code-gen-waf-integration-template-drivers)
+ [Command Line Parameters](#az-code-gen-waf-integration-command-line-parameters)
+ [Waf Specific Options](#az-code-gen-waf-integration-waf-options)

### Basic Integration

Inside the `wscript` file for the target that needs generated code, switch on the `az_code_gen` feature like so.

`features = ['az_code_gen'],`

Then name the files to feed the code generator as input, as the following example shows.

```
az_code_gen = [
    {
        'files' : ['MySourceFile.h'],
        'scripts' : ['MyTemplateDriver.py']
    }
],
```

In each case the given paths are taken relative to the target path.

Each time that target compiles, a code generation task feeds `MySourceFile.h` into the code generator. It additionally runs `MyTemplateDriver.py` to steer the output. For how to author a template driver, see [Template Drivers](az-code-gen-template-drivers.md).

### Advanced Integration

To define the code generator tasks it must run at build time, the AZ Code Generator Waf integration relies on passes. Each pass fixes the set of files, drivers, and environment settings the code generator runs with. For now, every pass runs in parallel and no dependency checking happens between passes.

The example below shows several passes being configured.

```
az_code_gen = [
    {
        'files' : ['MyCode/MySourceFile.h'],
        'scripts' : ['MyCode/MyTemplateDriver.py']
    },
    {
        'files' : ['MyOtherCode/MyOtherSourceFile.h'],
        'scripts' : ['MyOtherCode/MyOtherTemplateDriver.py']
    }
],
```

From that, the two code generation tasks below are produced.

1. Feed `MyCode/MySourceFile.h` to the code generator and run `MyCode/MyTemplateDriver.py` to steer the output.

1. Feed `MyOtherCode/MyOtherSourceFile.h` to the code generator and run `MyOtherCode/MyOtherTemplateDriver.py` to steer the output.

### Input Files

Every pass hands over a list of the files fed to the code generator as input. Besides plain entries, that list can carry string paths, nodes, and nested lists alike. Any string path or node sitting at the top level reaches the code generator on its own. Bear the following in mind:
+ Hand over a list, and the code generator works on every file or node in it at once. That buys you maximum flexibility, but the typical case is one input per task.
+ Standing up the Waf task and bootstrapping AZ Code Generator can cost real overhead. You can trim it by passing several input files within one list.
+ For each input file, the code generator runs the very same Clang and template driver pipeline.

The example below illustrates a handful of input file specifications.

```
# Finds this file relative to the build context source node
'files' : [bld.srcnode.find_or_declare('Code/Framework/AzCore/Tests/CodeGen.h')],

'files' : [
# Pass both MyClass.h and MyClass.cpp at the same time to code generator to get more
# information about MyClass than just the header. Note the nested lists.
    ['MyClass.h', 'MyClass.cpp']
]

'files' : [
    # Any and all variations are allowed, but because lists provide only one layer of grouping,
    # lists are allowed only at the top level.
    'MySourceFile.h',
    'MyOtherSourceFile.cpp',
    bld.srcnode.find_or_declare('Code/Framework/AzCore/Tests/CodeGen.h'),
    ['MyClass.h', 'MyClass.cpp']
]
```

### Template Drivers

To name the template drivers each code generation pass should use, supply a list of string paths taken relative to the target path, as the example below shows.

```
'scripts' : [
    '../../../Framework/AzFramework/CodeGen/AzClassCpp.py',
    '../../../Framework/AzFramework/CodeGen/AzEBusInline.py',
    '../../../Framework/AzFramework/CodeGen/AzReflectionCpp.py',
    '../../../Framework/AzFramework/CodeGen/AzClassInline.py'
],
```

### Command Line Parameters

Any command line parameter the generation utility accepts can be set per code generation pass. You do that by handing it a list of arguments, as the example below shows.

```
'arguments' : [
    '-OnlyRunDiagnosticsOnMainFile=true',
    '-SuppressDiagnostics=false',
    '-SuppressErrorsAsWarnings=false',
    '-output-redirection=file',
],
```

The complete parameter listing lives in [AZ Code Generator Parameters](az-code-gen-parameters.md).

### Waf Specific Options

Beyond those, the Waf integration offers extra options you can list per code generation pass, as the example below shows.

```
'options' : ['PrintOutputRedirectionFile'],
```

`PrintOutputRedirectionFile` – Used together with the `-output-redirection=file` parameter, this option has Waf give AZ Code Generator a path for stashing extra output while generating code. Whenever a task hits errors during the build, the path to that file gets reported.

`Profile` – This option switches on profiler timings for clang parsing and script execution inside the AZ Code Generator tool.
