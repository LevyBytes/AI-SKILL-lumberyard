# Template Driver Debugging

<a id="source-template-driver-debugging-az-console-creating-an-az-module-that-is-not-a-gem-using-the-twitch-chat-gem-"></a> <a id="source-overview"></a> <a id="source-template-driver-debugging"></a> <a id="source-template-driver-debugging-1"></a>

****

| --- |
| AZ Code Generator is in preview release and is subject to change. |

Template drivers run from the AZ Code Generator executable by way of Python, so debugging them outright isn't possible. You can still step through your driver and template code (Jinja2 included) using the `debug.py` file that ships with AZ Code Generator.

**To debug a template driver with a Python debugger like PyCharm or Visual Studio**

1. Have the debugger run the `Bin64\azcg\debug.py` file. That file kicks off the utility to produce the input JSON and then emulates a code-generation pass in Python, so you can debug as though attached to the utility.

1. Point the working directory at `Bin64\azcg`.

1. Put the arguments for `AzCodeGenerator.exe` into a file, one argument per line. Or reuse a Waf-generated arguments file as covered in [Waf Debugging with AZ Code Generator](waf-debugging-with-az-code-generator.md).

1. Hand that arguments file, with `@` in front of it, to the script as its argument.

These arguments have to be supplied:
   +  `-codegen-script` – Absolute path to the driver script you want to debug.
   +  `-input-path` – Absolute path that source file paths resolve against. Typically it matches the wscript location for a given target.
   +  `-input-file` – Relative path from the input path to the source file used as input.
   +  `-output-file` – Absolute path where the generated code gets written.

Once you've finished the preceding steps, you'll be ready to launch your debugger and set breakpoints in your driver script.

For the full rundown of AZ Code Generator parameters, see [AZ Code Generator Parameters](az-code-generator-parameters/waf-parameters.md).
