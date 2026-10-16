# Template Drivers: get_expected_tags, render_template_to_file, Parameters, render_templates, Minimal Template Driver

<a id="source-get_expected_tags"></a> <a id="source-render_template_to_file"></a> <a id="source-parameters"></a> <a id="source-render_templates"></a> <a id="source-parameters-1"></a> <a id="source-minimal-template-driver"></a>

Override the `get_expected_tags` method so it returns a list of tags every input file must contain. With the required tags missing, this driver is skipped.

**Important**
As of Lumberyard v1.6, this method is deprecated. After Lumberyard v1.6, all scripts run no matter the expected tags, and `get_expected_tags` is never invoked.

**Syntax**

```
get_expected_tags(self)
```

### render_template_to_file

Renders a template to disk. On top of that, this method registers the value of `output_file` as a dependency of Waf's `az_code_gen` task.

**Syntax**

```
render_template_to_file(self, template_file, template_kwargs, output_file, should_add_to_build=False)
```

#### Parameters

****

| Parameter | Description |
| --- | --- |
| template_file | A template's path, taken relative to the folder that houses the template driver .py file. |
| template_kwargs | A dictionary of key–value pairs forwarded to Jinja. For the most part, treat it as a passthrough for the jinja_args handed to render_templates, though tacking on extra key–value pairs is allowed. |
| output_file | The destination file for the rendered Jinja output, its path given relative to the target output folder. |
| should_add_to_build | A Boolean deciding whether Waf folds this file into the C++ build and linker. It defaults to false. |

### render_templates

Override `render_templates` to kick off template rendering by calling `render_template_to_file`.

**Syntax**

```
render_templates(self, input_file, **jinja_args)
```

#### Parameters

****

| Parameter | Description |
| --- | --- |
| input_file | Relative to the input path, this is the path used when Clang gets invoked. |
| jinja_args | Whatever raw data the intermediate JSON object holds once the template driver has preprocessed it. |

### Minimal Template Driver

At a minimum, a template driver has to derive from the `TemplateDriver` base class and supply a factory function that constructs the template driver.

```
from az_code_gen.base import *

class MyTemplateDriver(TemplateDriver):
    pass

# Factory function - called from launcher
def create_drivers(env):
    return [MyTemplateDriver(env)]
```

The `az_code_gen` module ships built into AZ Code Generator. It holds the `TemplateDriver` along with other useful methods drawn from the `base.py` file.

What `create_drivers` does is simply forward the Jinja environment used to render templates. You're free, though, to adjust the function so it does other work as the driver is instantiated.

**Note**
That bare-bones version above runs fine but turns out no output at all.


Prerequisites: [owning Template Drivers context](specifying-drivers-in-waf.md).
