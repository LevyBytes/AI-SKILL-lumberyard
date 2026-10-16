# Template Drivers: Rendering Templates, Configuring Automatic Build Injection, Preprocessing Intermediate Data

<a id="source-rendering-templates"></a> <a id="source-configuring-automatic-build-injection"></a> <a id="source-preprocessing-intermediate-data"></a>

For the driver to actually emit something, you have to implement the `render_templates` method, as in the following example.

```
from az_code_gen.base import *

class MyTemplateDriver(TemplateDriver):
    def render_templates(self, input_file, **jinja_args):
        self.render_template_to_file("MyTemplate.tpl", jinja_args, 'GeneratedCode.cpp')

# Factory function - called from launcher
def create_drivers(env):
    return [MyTemplateDriver(env)]
```

The `render_templates` method receives the relative `input_file` path along with whatever arguments came in from the `AZCodeGenerator.exe` utility. Typically that `input_file` path carries inputs such as the intermediate `json_object` that Clang built.

Template drivers can broaden this information through an `apply_transformations` implementation of their own. For more information, see [Preprocessing Intermediate Data](rendering-templates.md).

The `render_template_to_file` method accepts a template file, the argument key–value pairs to feed straight into the template engine, and an output path where the engine's render result gets written to disk.

### Configuring Automatic Build Injection

So far the example turns out a minimal `.cpp` file. As written above, it neither compiles nor links that `.cpp` file. That's fine if your plan is to bring the generated code in by hand with an `#include` inside another file.

To have the generated file folded into the build for you, hand the `should_add_to_build` parameter to the `render_template_to_file` method with a value of `true`. Setting that flag tells Waf the generated file should be compiled and linked into whatever target is presently building.

**Note**

Steer clear of `should_add_to_build` for header files, or for any other generated artifact that isn't C++ code meant to be compiled and linked.

What follows is a short sample of build-injected output.

```
from az_code_gen.base import *

class MyTemplateDriver(TemplateDriver):
    def render_templates(self, input_file, **jinja_args):
        self.render_template_to_file("MyTemplate.tpl", jinja_args, 'GeneratedCode.cpp', should_add_to_build=True)

# Factory function - called from launcher
def create_drivers(env):
    return [MyTemplateDriver(env)]
```

### Preprocessing Intermediate Data

There are times when massaging the intermediate data up front makes it easier for the template engine to digest. For that, override the `apply_transformations` method on your template driver. This method lets you reach the intermediate JSON data object directly, ahead of when it gets passed to `render_templates`. An example appears below.

```
from az_code_gen.base import *

class MyTemplateDriver(TemplateDriver):
    def render_templates(self, input_file, **jinja_args):
        self.render_template_to_file("MyTemplate.tpl", jinja_args, 'GeneratedCode.cpp')
 
    def apply_transformations(self, obj):
        obj['my_custom_data'] = 42

# Factory function - called from launcher
def create_drivers(env):
    return [MyTemplateDriver(env)]
```

To learn what sits inside the `obj` variable, see [Intermediate JSON Data Format](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-intermediate-json-data-format.md).


Prerequisites: [owning Template Drivers context](specifying-drivers-in-waf.md).
