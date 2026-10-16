# AZ Code Generator Integration with Waf: Input Files, Template Drivers, Command Line Parameters, Waf Specific Options

<a id="source-input-files"></a> <a id="source-template-drivers"></a> <a id="source-command-line-parameters"></a> <a id="source-waf-specific-options"></a>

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

The complete parameter listing lives in [AZ Code Generator Parameters](../az-code-generator-parameters/waf-parameters.md).

### Waf Specific Options

Beyond those, the Waf integration offers extra options you can list per code generation pass, as the example below shows.

```
'options' : ['PrintOutputRedirectionFile'],
```

`PrintOutputRedirectionFile` – Used together with the `-output-redirection=file` parameter, this option has Waf give AZ Code Generator a path for stashing extra output while generating code. Whenever a task hits errors during the build, the path to that file gets reported.

`Profile` – This option switches on profiler timings for clang parsing and script execution inside the AZ Code Generator tool.

Prerequisites: [owning command, object or section context](basic-integration.md).
