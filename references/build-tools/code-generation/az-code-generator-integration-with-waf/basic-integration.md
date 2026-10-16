# AZ Code Generator Integration with Waf: AZ Code Generator Integration with Waf, Basic Integration, Advanced Integration

<a id="source-az-code-generator-integration-with-waf"></a> <a id="source-az-code-generator-integration-with-waf-1"></a> <a id="source-basic-integration"></a> <a id="source-advanced-integration"></a>

****

| --- |
| AZ Code Generator is in preview release and is subject to change. |

Every Waf target can get at AZ Code Generator by way of the `az_code_gen` feature. The bulk of the Waf integration code sits in `dev\Tools\Build\waf-<version_number>\lmbrwaflib\az_code_generator.py`, which carries the `az_code_gen` feature that any `wscript` file is free to use.

What you have to provide at minimum is a list of the files to feed the code generator plus at least one template driver. The generator chews through that list one file at a time and fires off the templates the driver names. Files the driver produces are registered as dependencies of the build task. Those output files can also, if you want, be folded back into the C++ build for compilation. Each of their paths gets registered as an include path on its own — covering the build of the current target as well as the `export_header` entries.

**Topics**
+ [Basic Integration](basic-integration.md)
+ [Advanced Integration](basic-integration.md)
+ [Input Files](input-files.md)
+ [Template Drivers](input-files.md)
+ [Command Line Parameters](input-files.md)
+ [Waf Specific Options](input-files.md)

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

Each time that target compiles, a code generation task feeds `MySourceFile.h` into the code generator. It additionally runs `MyTemplateDriver.py` to steer the output. For how to author a template driver, see [Template Drivers](input-files.md).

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
