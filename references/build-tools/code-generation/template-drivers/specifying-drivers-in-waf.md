# Template Drivers

<a id="source-template-drivers-code-generation-templates-using-az-modules-to-initialize-gems-step-6-building-component-mode"></a> <a id="source-overview"></a> <a id="source-template-drivers"></a> <a id="source-template-drivers-1"></a> <a id="source-specifying-drivers-in-waf"></a> <a id="source-creating-a-template-driver-in-python"></a> <a id="source-methods-to-override-in-the-templatedriver-class"></a> <a id="source-add_dependency"></a> <a id="source-apply_transformations"></a>

****

| --- |
| AZ Code Generator is in preview release and is subject to change. |

Template drivers are Python scripts: they pick up the intermediate JSON data and steer it toward the Jinja2 output templates. These scripts preprocess what comes off the Clang front end, run the template rendering, and decide where on disk the generated output ends up.

Usually it's one or more code generation passes in WAF `wscript` files that call these scripts. A single Python script can point at several templates, which leaves plenty of room to maneuver, particularly when more than one template draws on the same preprocessed data.

**Topics**
+ [Specifying Drivers in Waf](specifying-drivers-in-waf.md)
+ [Creating a Template Driver in Python](specifying-drivers-in-waf.md)
+ [Minimal Template Driver](get-expected-tags.md)
+ [Rendering Templates](rendering-templates.md)
+ [Configuring Automatic Build Injection](rendering-templates.md)
+ [Preprocessing Intermediate Data](rendering-templates.md)

### Specifying Drivers in Waf

In each code generation pass, drivers are named by file. That file path is taken relative to the root of the `wscript` target. Every driver is run against every input file.

The structure of a sample Waf entry is shown below.

```
'az_code_gen' = [
    {
        'files': [ <files to gen> ],
        'scripts': [ <list of script file paths relative to current wscript folder> ]
    }
]
```

For more details on how to specify passes, see [AZ Code Generator Integration with Waf ](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-waf-integration.md).

### Creating a Template Driver in Python

Building a template driver in Python means importing the `TemplateDriver` base class and overriding its methods. You'll find the class's code in the `dev/Code/Tools/AzCodeGenerator/Scripts/az_code_gen/base.py` file.

AZ Code Generator injects this class into Python for you, so a plain `az_code_gen.base` import is all it takes, like so.

```
from az_code_gen.base import *
```

### Methods to Override in the TemplateDriver Class

To bring your template driver to life, override the following methods on the `TemplateDriver` class.

#### add_dependency

Call the `add_dependency` method to register a dependency on Waf's `az_code_gen` task by hand. Supply an absolute file path, which lets the render template name extra dependencies Waf wouldn't pick up on its own. Such dependencies might be external data files the templates draw on, or files that fed into generating the input data.

**Syntax**

```
add_dependency(self, dependency_file)
```

#### apply_transformations

Override the `apply_transformations` method to work on the raw JSON object, handed in through the `obj` parameter. Edits are made in place on that object. The object then travels onward down the pipeline and eventually arrives at `jinja_args` of `render_templates`. Whatever this method returns reaches the Jinja environment under the name `extra_data`.

**Syntax**

```
apply_transformations(self, obj)
```

For an example of this method, see [Preprocessing Intermediate Data](rendering-templates.md).
