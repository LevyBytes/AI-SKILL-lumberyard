# Custom Code Generator Annotations, Automating Boilerplate With Az Code Generator

> Lumberyard VFX, Particles, and Rendering reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Custom Code Generator Annotations; Automating boilerplate with AZ Code Generator.

## Custom Code Generator Annotations

### Custom Code Generator Annotations

****

| --- |
| AZ Code Generator is in preview release and is subject to change. |

Feeding extra data to your template driver is a matter of attaching annotations and tags onto your source code.

**Topics**
+ [Reference Annotations](#az-code-gen-custom-annotations-reference)
+ [Helper Macros](#az-code-gen-custom-annotations-helper-macros)
+ [Example Annotations](#az-code-gen-custom-annotations-examples)

### Reference Annotations

As you write custom code generator annotations, a good move is to look for examples among the annotations already present in the `dev/Code/Framework/AZCore/AZCore/Preprocessor/CodeGen.h` file. Those existing annotations lean on macros heavily, working around the fact that C++ has no proper annotation support.

Clang offers an `annotate` attribute readable at parse time. Using the helper macros provided, you can build new annotations, like the following.

```
__attribute__((annotate("<Some string here>")))
```

A macro wraps this attribute and turns its contents into strings the AZ Code Generator utility can parse.

### Helper Macros

For annotations, AZ Code Generator ships two helper macros: `AZCG_CreateAnnotation` and `AZCG_CreateArgumentAnnotation`.

### `AZCG_C`reateAnnotation

At its core, `AZCG_CreateAnnotation` is the macro that exposes the underlying Clang `annotate` attribute. Its definition follows.

```
// AZCG_CreateAnnotation
#define AZCG_CreateAnnotation(annotation) __attribute__((annotate(annotation)))
```

Whatever argument you hand `AZCG_CreateAnnotation` has to be a string.

### `AZCG_C`reateArgumentAnnotation

Annotation macros commonly reach for the `AZCG_CreateArgumentAnnotation` macro. Its definition follows.

```
// AZCG_CreateArgumentAnnotation
#define AZCG_CreateArgumentAnnotation AZCG_CreateAnnotation(AZ_STRINGIZE(annotation_name) "(" AZ_STRINGIZE((__VA_ARGS__)) ")")
```

The `AZCG_CreateArgumentAnnotation` macro takes an `annotation_name` argument plus any number of variable arguments. Whatever you pass to the variable arguments gets collapsed down into one string for the AZ Code Generator to parse.

### Example Annotations

Some example annotations appear in this section. The first forwards its arguments to the underlying macro, the second drops an annotation within a class, and the third feeds code back into the file it originated from.

### Simple Annotation

The example below builds a new annotation named `AzExample` that forwards its arguments along to the underlying macro.

```
//Sample Annotation
#define AzExample(...) AZCG_CreateArgumentAnnotation(AzExample, __VA_ARGS__)
```

Here the annotation's private and public names happen to match. The external and internal names, however, don't have to line up.

You can hang the `AzExample` annotation off most things in C++, as the example below shows.

```
// Sample Tag Usage
class ExampleClass
{
    AzExample(description("I am data!"))
    int m_myData;
}
```

Inside the generated intermediate data object, the tags from within the annotation land in JSON form, as below. A little data was stripped out for readability.

```
// Sample Tag JSON
{
    "type": "class",
    "name": " ExampleClass",
    "annotations" : {},
    "fields": [
        {
            "name": "m_myData",
            "annotations" : {
                "description" : "I am data!"
                }
            }
        }
    ]
}
```

### Class Annotation Example

The next example instructs the AZ Code Generator utility to pin a free-floating annotation onto a class.

```
// Class Tag Macro
#define AzExampleClass(...) AZCG_CreateArgumentAnnotation(AzExampleClass, Class_Attribute, __VA_ARGS__) int AZ_JOIN(m_azCodeGenInternal, __COUNTER__);
```

`AzExampleClass` – Specifies the annotation name `AzExampleClass` (in place of `AzExample`, used in the previous example).

`Class_Attribute` – Makes the AZ Code Generator utility attach the attribute to the class holding the annotation. The annotation lands in the `annotations` property of the class object.

`__VA_ARGS__` – Specifies extra parameters that get folded into a single string and handed to the AZ Code Generator utility for parsing.

`int AZ_JOIN(m_azCodeGenInternal, __COUNTER__)` – `AZ_JOIN` is a helper macro that takes two macro-level entries and fuses them together without turning them into strings. Since Clang insists that annotation attributes attach to a function or variable, this example leans on `AZ_JOIN` plus a temporary integer member variable to do so. That temporary integer member variable is then ignored.

Tacking the new tag onto the previous example yields the following code:

```
//Class Tag Example
class ExampleClass
{
    AzExampleClass(MyExampleClassTags::description("I am an example class!"));
    AzExample(MyExamplePropertyTags::description("I am data!"))
    int m_myData;
}
```

That yields the following intermediate JSON object. Some data was stripped out for ease of comprehension.

```
// Class Tag JSON
"type": "class",
"name": "SampleClass",
"annotations" : {
    "MyExampleClassTags::description" : "I am an example class!"
},
"fields": [
    {
        "name": "m_myData",
        "annotations" : {
            "MyExamplePropertyTags::description" : "I am data!"
        }
    }
]
```

You'll see the JSON above doesn't match the JSON in the intermediate files that come with the AZ framework exactly. The reason is that Lumberyard namespaces its tags so as to give the tags on its drivers and templates a hierarchy too. We suggest importing the `clang_cpp.py` file and running `format_cpp_annotations(json_object)` over the intermediate JSON. Doing so unlocks every handy pattern and function in our drivers and scripts.

Below is that same intermediate JSON object after `format_cpp_annotations()` has processed it.

```
// Output of format_cpp_annotations()
"type": "class",
    "name": "SampleClass",
    "annotations" : {
        "MyExampleClassTags": {
           "description" : "I am an example class!"
        }
    },
    "fields": [
        {
            "name": "m_myData",
            "annotations" : {
                "MyExamplePropertyTags": {
                    "description" : "I am data!"
                 }
            }
        }
    ]
```

### Generated Code Injection Example

This next example shows how to inject generated code automatically back into the original file. Taking the `AzExampleClass` annotation built earlier, it pushes code into the example class.

```
// Code Injection Macro
#if defined(AZ_CODE_GENERATOR)
#   define AzExampleClass(ClassName, ...) AZCG_CreateArgumentAnnotation(AzExampleClass, Class_Attribute, identifier(ClassName), __VA_ARGS__) int AZ_JOIN(m_azCodeGenInternal, __COUNTER__);
#else
#   define AzExampleClass(ClassName, ...) AZ_JOIN(AZ_GENERATED_CODE_,ClassName)
#endif // AZ_CODE_GENERATOR
```

A new required parameter, `ClassName`, joins the updated annotation; it's the identifier used to inject the code. That identifier reaches Clang as `identifier(ClassName)`, and the data feeds into the intermediate JSON.

Up to now the annotation macro outside of `AZ_CODE_GENERATOR` has stayed blank. What comes next is making it expand into the code-generated macro's identifier. That makes the generated code stand in for the macro annotation once the generated file is dropped into an `#include` statement.

To pull this off, the example sets the macro to become `AZ_JOIN(AZ_GENERATED_,ClassName)`. As before, `AZ_JOIN` renders this here as `AZ_GENERATED_CODE_ExampleClass`. The `ClassName` parameter hands over a compile-time name for the generated macro.

**Note**
There's no requirement that `ClassName` be the literal name of the class where the tag is used. Other tags built on this mechanism may ask only for some unique identifier.

Updating the previous example code yields the following:

```
// Generated Injection Code
class ExampleClass
{
      AzExampleClass(ExampleClass, description("I am an example class!"));
      AzExample(description("I am data!"))
      int m_myData;
}
```

That code yields the following intermediate JSON. Notice the new identifier annotation now on the class. Some data was stripped out for readability.

```
// Generated Code Injection JSON
"type": "class",
"name": "SampleClass",
"annotations" : {
       "AzExampleClass" :  {
              "identifier" : "ExampleClass",
              "description" : "I am an example class!"
       }
},
"fields": [
       {
              "name": "m_myData",
              "annotations" : {
                     "AzExample" : {
                             "description" : "I am data!"
                     }
              }
       }
]
```

This result won't compile until the template code below, paired with the annotation, produces the macro you're after.

```
// Template Code
{% if class.annotations.identifier is defined %}
#define AZ_GENERATED_CODE_{{ asStringIdentifier(class.annotations.identifier) }}\
public: \
{# This method is injected for all classes with the AzExampleClass tag #}
bool IsExampleClass(void) { return true; }
{% endif %}
```

That, in turn, generates the following code ready for injection:

```
// Generated Code for Injection
#define AZ_GENERATED_CODE_ExampleClass \
     bool IsExampleClass(void) { return true; }
```

Drop the generated header into an `#include` statement within the original code, and whatever sits in this macro gets injected into `ExampleClass`.

## Automating boilerplate with AZ Code Generator

### Automating boilerplate with AZ Code Generator

****

| --- |
| AZ Code Generator is in preview release and is subject to change. |

AZ Code Generator is a command line utility that produces source code (or any data or text) from source code you've specially tagged. Reach for it when the shape of the intended code is known ahead of time, so templates can be authored for it. Serialization or reflection boilerplate, say, is the kind of thing it can churn out.

AZ Code Generator takes a roster of existing C++ source and/or header files, parses them, turns out intermediate data in JSON form, and hands that data along to a series of templates.

How the generated code gets laid out is dictated by the templates. Templates raise coding efficiency by making automatic updates to boilerplate code possible: revise a template and, come the next build, all related generated code is regenerated. That spares you from hand-editing glue code or from leaning on fragile find-and-replace passes that invite errors.

![[Image NOT FOUND]]

**Topics**
+ [Workflow Summary](#az-code-gen-intro-workflow-summary)
+ [Waf](#az-code-gen-intro-waf)
+ [Clang](#az-code-gen-intro-clang)
+ [Intermediate JSON Data](#az-code-gen-intro-intermediate-json-data)
+ [AZ Code Generator and Python](#az-code-gen-intro-python)
+ [Template Drivers and Template Rendering](#az-code-gen-intro-template-drivers-rendering)
+ [Generated Files](#az-code-gen-intro-generated-files)
+ [AZ Code Generator Integration with Waf](az-code-gen-waf-integration.md)
+ [AZ Code Generator Parameters](az-code-gen-parameters.md)
+ [Code Generation Templates](az-code-gen-templates.md)
+ [Template Drivers](az-code-gen-template-drivers.md)
+ [Custom Code Generator Annotations](az-code-gen-custom-annotations.md)
+ [Waf Debugging with AZ Code Generator](az-code-gen-waf-debugging.md)
+ [Template Driver Debugging](az-cod-gen-template-driver-debugging.md)
+ [Debugging the AZ Code Generator Utility](az-code-gen-utility-debugging.md)
+ [Intermediate JSON Data Format](az-code-gen-intermediate-json-data-format.md)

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

AZ Code Generator is woven fully into the [Using the Waf Build System](waf-intro.md). To invoke AZ Code Generator, use the Waf `az_code_gen` feature. We recommend going through Waf rather than starting the `AzCodeGenerator.exe` utility from the command line.

For examples and more information about the Waf integration, see [AZ Code Generator Integration with Waf ](az-code-gen-waf-integration.md).

### Clang

By default, the front end of AZ Code Generator is a [Clang] parser/compiler aimed at C++ source code. AZ Code Generator hands source code (which may carry custom tags) to Clang to parse and builds the intermediate JSON data object from it. Holding full control over Clang's parser and compilation phase, AZ Code Generator can selectively suppress or enable features such as diagnostics. That control lets it skip source code that might fail to compile yet still try to assemble a complete intermediate object.

### Intermediate JSON Data

What the Clang front-end compiler outputs is an intermediate JSON data structure, which the generator passes on to templates for the next stage of processing. A sample intermediate JSON data object follows.

```
[
    {
        'name' : 'Component',
        'qualified_name' : 'AZ::Component',
        'fields' : [],
        'bases' : [],
        'meta' : {
            'path' : 'D:\\Repo\\Ly\\branches\\AzComponents\\Code\\Tools\\AzCodeGenerator\\CodeGenTest.h'
        },
        'type' : 'class',
        'annotations' : {},
        'methods' : []
    },
    {
        'name' : 'TestingClass',
        'qualified_name' : 'TheNamespace::TestingClass',
        'fields' : [
            {
                'type' : 'float',
                'name' : 'm_field2',
                'qualified_name' : 'TheNamespace::TestingClass::m_field2',
                'annotations' : {}
            }
        ],
        'bases' : [
            {
                'name' : 'Component',
                'qualified_name' : 'AZ::Component'
            }
        ],
        'meta' : {
            'path' : 'D:\\Repo\\Ly\\branches\\AzComponents\\Code\\Tools\\AzCodeGenerator\\CodeGenTest.h'
        },
        'type' : 'class',
        'annotations' : {},
        'methods' : [
            {
                'params' : ['type', 'int', 'name', 'version'],
                'name' : 'CreateArgumentAnnotation',
                'qualified_name' : 'TheNamespace::TestingClass::CreateArgumentAnnotation',
                'annotations' : {}
            }
        ]
    }
]
```

For complete syntax of the intermediate JSON data object, see [Intermediate JSON Data Format](az-code-gen-intermediate-json-data-format.md).

### AZ Code Generator and Python

To run template drivers and render [Jinja] templates, AZ Code Generator relies on Python 3.7 or later. Through the Python C API, the `azcg_extension` module extends Python with methods that let template drivers report dependencies, errors, and useful informational output. On Windows, Python 3.7 is bundled in the Lumberyard `dev/Tools/Python` directory. On macOS, AZ Code Generator falls back on the Python that ships with the operating system.

**Note**
To debug Python C API calls under AZ Code Generator, you'll need to download [CPython]. Then build it for whichever debug OS you have in mind.

### Template Drivers and Template Rendering

Template drivers written in Python give you the chance to reshape the intermediate data structure before it reaches the template engine. Once preprocessing is finished, the template driver may have the Jinja2 template engine render one template or many, depending on the generated code you're after.

For its template engine, AZ Code Generator uses [Jinja2], which the Python [easy_install] script downloads into the `\dev\Tools\Python\3.7.5\windows\Scripts` directory. From there the engine is copied into the Lumberyard `3rdParty\jinja2` directory. Lumberyard also supplies a `jinja_extensions` module of helper methods you can call from inside templates. Those extensions are kept in the `dev/Code/Tools/AzCodeGenerator/Scripts/jinja_extensions/` directory. For examples and more information about Jinja templates, see [Code Generation Templates](az-code-gen-templates.md).

### Generated Files

The sample output below came out of a serialization template. For readability, the reference JSON object has been formatted.

```
/////////////////////////////////////////////////////////
/////////////////////////////////////////////////////////
// THIS CODE IS AUTOGENERATED, DO NOT MODIFY
/////////////////////////////////////////////////////////
/////////////////////////////////////////////////////////
#include "stdafx.h"
#include <AZCore/Rtti/ReflectContext.h>
#include <AzCore/Rtti/Rtti.h>
#include <AzCore/Serialization/SerializeContext.h>
#include <AzCore/Math/Vector3.h>
#include "D:/Repo/Ly/branches/AzComponents/Code/Tools/AzCodeGenerator/CodeGenTest.h"
namespace Components
{
    void TestingClassReflect(AZ::ReflectContext* reflection)
    {
        AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(reflection);
        if (serializeContext)
        {
            serializeContext->Class<TestingClass>()
                     ->SerializerForEmptyClass()                 ;
        }
    }
}
///////////////////////////////////////////////////////////////
/*
// Reference JSON object
[{
   'name':'Component',
   'qualified_name':'AZ::Component',
   'fields':[

],
   'bases':[

],
   'meta':{
      'path':'D:\\Repo\\Ly\\branches\\AzComponents\\Code\\Tools\\AzCodeGenerator\\CodeGenTest.h'
   },
   'type':'class',
   'annotations':{

},
   'methods':[

]
},
{
   'name':'TestingClass',
   'qualified_name':'TheNamespace::TestingClass',
   'fields':[
      {
         'type':'float',
         'name':'m_field2',
         'qualified_name':'TheNamespace::TestingClass::m_field2',
         'annotations':{

}
      }
   ],
   'bases':[
      {
         'name':'Component',
         'qualified_name':'AZ::Component'
      }
   ],
   'meta':{
      'path':'D:\\Repo\\Ly\\branches\\AzComponents\\Code\\Tools\\AzCodeGenerator\\CodeGenTest.h'
   },
   'type':'class',
   'annotations':{

},
   'methods':[
      {
         'params':[
            'type',
            'int',
            'name',
            'version'
         ],
         'name':'CreateArgumentAnnotation',
         'qualified_name':'TheNamespace::TestingClass::CreateArgumentAnnotation',
         'annotations':{

}
      }
   ]
}]
*/
```
