# Automating boilerplate with AZ Code Generator

<a id="source-intermediate-json-data"></a> <a id="source-az-code-generator-and-python"></a> <a id="source-template-drivers-and-template-rendering"></a> <a id="source-generated-files"></a>

What the Clang front-end compiler outputs is an intermediate JSON data structure, which the generator passes on to templates for the next stage of processing. A sample intermediate JSON data object follows.

```
[
  {
    "name": "Component",
    "qualified_name": "AZ::Component",
    "fields": [],
    "bases": [],
    "meta": {
      "path": "D:\\Repo\\Ly\\branches\\AzComponents\\Code\\Tools\\AzCodeGenerator\\CodeGenTest.h"
    },
    "type": "class",
    "annotations": {},
    "methods": []
  },
  {
    "name": "TestingClass",
    "qualified_name": "TheNamespace::TestingClass",
    "fields": [
      {
        "type": "float",
        "name": "m_field2",
        "qualified_name": "TheNamespace::TestingClass::m_field2",
        "annotations": {}
      }
    ],
    "bases": [
      {
        "name": "Component",
        "qualified_name": "AZ::Component"
      }
    ],
    "meta": {
      "path": "D:\\Repo\\Ly\\branches\\AzComponents\\Code\\Tools\\AzCodeGenerator\\CodeGenTest.h"
    },
    "type": "class",
    "annotations": {},
    "methods": [
      {
        "params": [
          "type",
          "int",
          "name",
          "version"
        ],
        "name": "CreateArgumentAnnotation",
        "qualified_name": "TheNamespace::TestingClass::CreateArgumentAnnotation",
        "annotations": {}
      }
    ]
  }
]
```

For complete syntax of the intermediate JSON data object, see [Intermediate JSON Data Format](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-intermediate-json-data-format.md).

### AZ Code Generator and Python

To run template drivers and render [Jinja] templates, AZ Code Generator relies on Python 3.7 or later. Through the Python C API, the `azcg_extension` module extends Python with methods that let template drivers report dependencies, errors, and useful informational output. On Windows, Python 3.7 is bundled in the Lumberyard `dev/Tools/Python` directory. On macOS, AZ Code Generator falls back on the Python that ships with the operating system.

**Note**
To debug Python C API calls under AZ Code Generator, you'll need to download [CPython]. Then build it for whichever debug OS you have in mind.

### Template Drivers and Template Rendering

Template drivers written in Python give you the chance to reshape the intermediate data structure before it reaches the template engine. Once preprocessing is finished, the template driver may have the Jinja2 template engine render one template or many, depending on the generated code you're after.

For its template engine, AZ Code Generator uses [Jinja2], which the Python [easy_install] script downloads into the `\dev\Tools\Python\3.7.5\windows\Scripts` directory. From there the engine is copied into the Lumberyard `3rdParty\jinja2` directory. Lumberyard also supplies a `jinja_extensions` module of helper methods you can call from inside templates. Those extensions are kept in the `dev/Code/Tools/AzCodeGenerator/Scripts/jinja_extensions/` directory. For examples and more information about Jinja templates, see [Code Generation Templates](../code-generation-templates/simple-example.md).

### Generated Files

The sample output below came out of a serialization template. For readability, the reference JSON object has been formatted.


Prerequisites: [owning Automating boilerplate with AZ Code Generator context](workflow-summary.md).
