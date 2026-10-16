# Automating boilerplate with AZ Code Generator: Automating boilerplate with AZ Code Generator, Workflow Summary, Waf, Clang

<a id="source-automating-boilerplate-with-az-code-generator"></a> <a id="source-automating-boilerplate-with-az-code-generator-1"></a> <a id="source-workflow-summary"></a> <a id="source-waf"></a> <a id="source-clang"></a>

****

| --- |
| AZ Code Generator is in preview release and is subject to change. |

AZ Code Generator is a command line utility that produces source code (or any data or text) from source code you've specially tagged. Reach for it when the shape of the intended code is known ahead of time, so templates can be authored for it. Serialization or reflection boilerplate, say, is the kind of thing it can churn out.

AZ Code Generator takes a roster of existing C++ source and/or header files, parses them, turns out intermediate data in JSON form, and hands that data along to a series of templates.

How the generated code gets laid out is dictated by the templates. Templates raise coding efficiency by making automatic updates to boilerplate code possible: revise a template and, come the next build, all related generated code is regenerated. That spares you from hand-editing glue code or from leaning on fragile find-and-replace passes that invite errors.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-intro.md)

**Topics**
+ [Workflow Summary](workflow-summary.md)
+ [Waf](workflow-summary.md)
+ [Clang](workflow-summary.md)
+ [Intermediate JSON Data](intermediate-json-data.md)
+ [AZ Code Generator and Python](intermediate-json-data.md)
+ [Template Drivers and Template Rendering](intermediate-json-data.md)
+ [Generated Files](intermediate-json-data.md)
+ [AZ Code Generator Integration with Waf](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-waf-integration.md)
+ [AZ Code Generator Parameters](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-parameters.md)
+ [Code Generation Templates](../code-generation-templates/simple-example.md)
+ [Template Drivers](../template-drivers/specifying-drivers-in-waf.md)
+ [Custom Code Generator Annotations](../custom-code-generator-annotations/reference-annotations.md)
+ [Waf Debugging with AZ Code Generator](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-waf-debugging.md)
+ [Template Driver Debugging](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-cod-gen-template-driver-debugging.md)
+ [Debugging the AZ Code Generator Utility](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-utility-debugging.md)
+ [Intermediate JSON Data Format](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-intermediate-json-data-format.md)

### Workflow Summary

The steps below describe the way AZ Code Generator teams up with Waf to generate code.

1. For whatever `.h` and `.cpp` source files the `wscript` file names, the Waf build system invokes AZ Code Generator.

1.  Over those specified files, AZ Code Generator runs one or more passes.

1. Within each pass, the following takes place:

1. For each source file it's handed, AZ Code Generator leans on the Clang front-end compiler to build an abstract syntax tree (AST). Clang's parser attempts to compile the input, and for extra speed it can be told to skip past `#include` statements and suppress every error.

1. That AST is then translated into an intermediate JSON format.

1. As a Python script, the intermediate JSON object passes into a template driver and onward into a Jinja2 template. Each driver and template carries out its own particular code generation tasks.

1. On the intermediate JSON object, the template driver runs whatever preprocessing you've asked for.

1. From there the intermediate JSON moves on to the Jinja2 templates.

1. A single template driver can carry any number of templates, and those can write to any number of output files; several templates may share one output file or use different ones, whatever the template driver creator prefers.

1. AZ Code Generator hands a list of the generated files back to the Waf build system.

1. The Waf build system then finishes the build process, folding the generated code into the build.

The sections that follow go deeper into this process.

### Waf

AZ Code Generator is woven fully into the [Using the Waf Build System](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-intro.md). To invoke AZ Code Generator, use the Waf `az_code_gen` feature. We recommend going through Waf rather than starting the `AzCodeGenerator.exe` utility from the command line.

For examples and more information about the Waf integration, see [AZ Code Generator Integration with Waf ](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-waf-integration.md).

### Clang

By default, the front end of AZ Code Generator is a [Clang] parser/compiler aimed at C++ source code. AZ Code Generator hands source code (which may carry custom tags) to Clang to parse and builds the intermediate JSON data object from it. Holding full control over Clang's parser and compilation phase, AZ Code Generator can selectively suppress or enable features such as diagnostics. That control lets it skip source code that might fail to compile yet still try to assemble a complete intermediate object.
