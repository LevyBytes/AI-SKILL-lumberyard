# Debugging the AZ Code Generator Utility

<a id="source-debugging-the-az-code-generator-utility"></a> <a id="source-debugging-the-az-code-generator-utility-1"></a> <a id="source-prerequisites"></a> <a id="source-windows-debugging"></a> <a id="source-macos-debugging"></a> <a id="source-debugging-the-az-code-generator-utility-from-the-waf-build"></a> <a id="source-setting-visual-studio-debug-arguments"></a>

****

| --- |
| AZ Code Generator is in preview release and is subject to change. |

While working with Waf and the AZ Code Generator utility, you may find yourself needing to [debug Waf Python scripts](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-waf-debugging.md) and your [template drivers](../az-code-generator-integration-with-waf/input-files.md). Stepping through the AZ Code Generator utility itself is possible too, though that's seldom required. To do so, use Visual Studio on Windows or Xcode on macOS.

**Topics**
+ [Prerequisites](prerequisites.md#source-prerequisites)
+ [Debugging the AZ Code Generator Utility from the Waf build](prerequisites.md)
+ [Setting Visual Studio Debug Arguments](prerequisites.md)
+ [Setting Xcode Debug Arguments](setting-xcode-debug-arguments.md)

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

1. Work through the Windows debugging setup described in [Prerequisites](prerequisites.md#source-prerequisites).

1.  Over in the **Visual Studio Solution Explorer**, give **AzCodeGenerator** a right-click and pick **Properties**.

1.  Under **Debugging**, paste whatever path leads to your arguments file into **Command Arguments**.

1.  Close the **Property** window by clicking **OK**.

1.  Right-click **AzCodeGenerator**, then click **Set as StartUp Project**.

1.  Launch the debugger by pressing **F5**.
