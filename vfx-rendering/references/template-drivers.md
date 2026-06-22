# Template Drivers, Code Generation Templates, Using Az Modules To Initialize Gems, Step 6 Building Component Mode

> Lumberyard VFX, Particles, and Rendering reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Template Drivers; Code Generation Templates; Using AZ Modules to Initialize Gems; Step 6: Building Component Mode.

## Template Drivers

### Template Drivers

****

| --- |
| AZ Code Generator is in preview release and is subject to change. |

Template drivers are Python scripts: they pick up the intermediate JSON data and steer it toward the Jinja2 output templates. These scripts preprocess what comes off the Clang front end, run the template rendering, and decide where on disk the generated output ends up.

Usually it's one or more code generation passes in WAF `wscript` files that call these scripts. A single Python script can point at several templates, which leaves plenty of room to maneuver, particularly when more than one template draws on the same preprocessed data.

**Topics**
+ [Specifying Drivers in Waf](#az-code-gen-template-drivers-specifying-in-waf)
+ [Creating a Template Driver in Python](#az-code-gen-template-drivers-python)
+ [Minimal Template Driver](#az-code-gen-template-drivers-minimal-template-driver)
+ [Rendering Templates](#az-code-gen-template-drivers-rendering-templates)
+ [Configuring Automatic Build Injection](#az-code-gen-template-drivers-configuring-automatic-build-injection)
+ [Preprocessing Intermediate Data](#az-code-gen-template-drivers-pre-processing-intermediate-data)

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

For more details on how to specify passes, see [AZ Code Generator Integration with Waf ](az-code-gen-waf-integration.md).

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

For an example of this method, see [Preprocessing Intermediate Data](#az-code-gen-template-drivers-pre-processing-intermediate-data).

#### get_expected_tags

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

### Rendering Templates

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

Template drivers can broaden this information through an `apply_transformations` implementation of their own. For more information, see [Preprocessing Intermediate Data](#az-code-gen-template-drivers-pre-processing-intermediate-data).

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

To learn what sits inside the `obj` variable, see [Intermediate JSON Data Format](az-code-gen-intermediate-json-data-format.md).

## Code Generation Templates

### Code Generation Templates

****

| --- |
| AZ Code Generator is in preview release and is subject to change. |

To render its output, AZ Code Generator turns to the [Jinja2] template engine for Python. Jinja produces plain text into which variable and logic statements are embedded.

Jinja templates aim to stay highly readable and to echo the layout of whatever output you want; processing runs from top to bottom. Whatever text lives outside a control block in the template passes straight through to the output.

Below are a few example templates. Should you want more on building Jinja templates, see the [Jinja Template Designer Documentation].

**Topics**
+ [Simple Example](#az-code-gen-templates-simple-example)
+ [Complex Example](#az-code-gen-templates-complex-example)
+ [Template Data](#az-code-gen-templates-template-data)

### Simple Example

At its simplest, a Jinja template swaps text variables into preset spots within the output, like this:

```
// Here's a {{ variable_name }} !!
int {{ variable_name }} = {{ variable_value }};
```

For this example, the following input is handed to the Jinja template.

```
{
    'variable_name' = 'foo',
    'variable_value' = 42
}
```

That produces the output shown next.

```
// Here's a foo !!
int foo = 42;
```

### Complex Example

Jinja can handle reasonably involved logic, including branching and looping control structures. The template below generates a class whose public and private variables come from the supplied input:

```
// This class is auto-generated!
class {{ class.name }}
{
public:
    virtual ~{{ class.name }}() = default;

{% if class.members is defined %}
    {% for member_var in class.members if member_var.visibility is 'public' -%}
    {{ member_var.type }} m_{{ member_var.name }}{{ if member_var.value is defined }} = {{ member_var.value }}{{ endif }};
    {%- endfor %}
{% endif %}
private:
{% if class.members is defined %}
    {% for member_var in class.members if member_var.visibility is 'private' -%}
    {{ member_var.type }} m_{{ member_var.name }}{{ if member_var.value is defined }} = {{ member_var.value }}{{ endif }};
    {%- endfor %}
{% endif %}
};
```

For this example, the Jinja template receives the following input.

```
{
    'class' : {
        'name' : 'MyClass',
        'members' : [
            {
                'name' : 'foo',
                'type' : 'int',
                'visibility' : 'public'
            },
            {
                'name' : 'bar',
                'type' : 'long',
                'visibility' : 'public',
            },
            {
                'name' : 'secretSauce',
                'type' : 'float',
                'visibility' : 'private',
                'value' : '98.6f'
            }
        ]
    }
}
```

From that, the template emits the following output.

```
// This class is auto-generated!
class MyClass
{
public:
    virtual ~MyClass() = default;

int m_foo;
    long m_bar;
private:
    float m_secretSauce = 98.6f;
};
```

### Template Data

Exactly what a template can reach is governed entirely by the Python [template driver](az-code-gen-template-drivers.md).

The table that follows enumerates the variables that get added to the Jinja environment automatically.

****

| Variable | Description |
| --- | --- |
| extra_data | Python object that holds the data the template driver's [apply_transformations](az-code-gen-template-drivers.md#az-code-gen-template-drivers-templatedriver-class-methods-apply-transformations) method returned. |
| extra_str | String holding the contents of extra_data rendered as JSON. |
| json_object | Python object holding the decoded intermediate JSON once the template driver has processed it. |
| json_str | String holding the encoded intermediate JSON once the template driver has processed it. |

For details on the intermediate output, see [Intermediate JSON Data Format](az-code-gen-intermediate-json-data-format.md).

**Note**
Since Jinja ships with a deliberately limited feature set, trying to carry out elaborate data transformations inside Jinja templates yields overly tangled, generally unreadable templates. That's why we suggest doing any heavy data manipulation in the template driver before it ever reaches the Jinja template engine. For more, see [Template Drivers](az-code-gen-template-drivers.md).

## Using AZ Modules to Initialize Gems

### Using AZ Modules to Initialize Gems

AZ modules are code libraries built to slot into Lumberyard games and tools. Picture an AZ module as a chunk of C++ compiled into either a static or a dynamic library — a `.lib` or a `.dll` — that puts particular initialization functions in place. The moment a Lumberyard application boots, each module is loaded and those initialization functions fire. By way of them the module wires itself into core technologies: reflection, serialization, [event buses](ebus-intro.md), and the [Working with component entities](component-intro.md).

Pulling your gem's contents up into the global environment is something Lumberyard leans on the AZ module interface to do. Bound to every application is one lone entity, the [system entity](az-module-system-entities-configuring.md), and an AZ module is free to hang components on it ahead of activation. Those components hung on the system entity earn the name system components. By and large they're singleton- or manager-style objects that pool resources or hand them off to game components and other systems. As with any entity, a system entity needs its dependencies satisfied; rest assured whatever you depend on has booted and is available once your system component activates.

Modules aren't a new concept for Lumberyard. The Lumberyard game engine is, in point of fact, built out of a pile of older-style modules. Those legacy modules have done well by the engine over the years, yet they bring a handful of weaknesses that AZ modules set out to fix, as the next section lays out.

At present Lumberyard runs both legacy and AZ modules, but its trajectory is toward AZ modules. From Lumberyard 1.5 on, a gem can carry AZ module code, and spinning up a fresh gem is the quickest route to a working new AZ module.

**Note**
The AZCore C++ library, on which AZ modules are constructed, owns the AZ namespace. Those letters *AZ* stand for Amazon; it's a preview-stage name bearing no relation to [Amazon Availability Zones], and it may change.

### Comparing AZ Modules to Legacy Modules

As laid out in the table below, AZ modules carry a clear edge over their legacy counterparts:

****

| --- |--- |--- |
| Topic | Legacy Modules | AZ Modules |
| Compatibility | You can turn a module into an AZ module without sacrificing any functionality.  | Whatever a legacy module pulls off, an AZ module can pull off too. The bulk of AZ module code would happily sit inside a legacy module, but legacy modules likely won't get along with the AZ-module-based Lumberyard tools yet to arrive. |
| Ease of adding services (singleton classes) to modules | Tacking on a service typically drags you into editing CryCommon files: the CryCommon directory needs a file for the singleton's class interface, and gEnv needs a variable that holds the singleton.  | A module assembles components and bolts them onto the system entity. None of the game engine files have to be touched. |
| Ease of use for low-level application features |  Loading late as they do, modules can't furnish low-level features to an application. Each critical feature is forced into one module that loads before the rest.  | Right at the front of the application's startup, modules load and then come up across separate stages. That means any module can put a low-level feature on the table early for the others to lean on afterward. |
| Exposure of properties | There's no consistent way for modules to let users tune a service's settings. Certain services pull settings out of .xml files in the assets directory, and those get edited by hand. | A system component's properties get surfaced to the Lumberyard reflection system by AZ modules. That reflection system then passes the property information along to all the other components. |
| Game engine dependency | Modules are stuck running in the game engine and don't extend gracefully to tools without game code. | Modules carry no tie to the game engine and run fine outside of it. |
| Initialization functions | CryEngine is what the function parameters are bound to. | The AZ framework is what the function parameters are bound to; see the section that follows for more.  |
| Order of initialization | Because singleton code so often relies on what other singletons provide, modules are forced to come up in one very specific sequence — a sequence that isn't obvious. Someone who hasn't seen the module code will struggle to figure their load order out. | Every module declares, out in the open, which system components it depends on. With all system components reviewed, they get ordered against those dependencies and brought up in the right sequence. No module is second-class. |

### A Self-Aware Method of Initialization

Legacy modules come up in a fixed sequence. Since `CrySystem` is loaded and brought online before the game module, it's on the hook to supply every low-level system — logging, file I/O, and the like — that a later module might lean on. The game module can't supply those low-level systems on its own, since it comes online too late.

AZ modules turn that on its head: every one loads as soon as it can, then initializes across stages. Because each module lays out, openly, which system components it relies on, the whole set of system components can be looked over up front, ordered by dependency, and [initialized in the appropriate order](az-module-system-components.md#az-module-system-components-smart-initialization-order). That opens the door to standing up low-level functionality — a homegrown logging system, say — straight from a game module. For more on how components get ordered for initialization, see [The AZ Bootstrapping Process](az-module-bootstrap.md).

### Relationship with the AZ Framework

AZ modules are designed to pair with the AZ framework — a bundle of Lumberyard technologies covering reflection, serialization, [event buses](ebus-intro.md), and the [Working with component entities](component-intro.md). While the framework backs game development, it reaches well beyond it. Take Lumberyard tooling such as the Lumberyard Setup Assistant, [Using Asset Processor](asset-pipeline-processor.md), and the component entity system: they're built on the AZ framework and AZ modules yet carry no game code at all. As the Resource Compiler assembles slices, it brings AZ modules in so it can extract reflection details about the components they hold.

As code libraries written against the AZ framework, AZ modules come pre-equipped: the moment an AZ framework application loads one, that module already knows how to do work like collecting reflection data about whatever data types are declared within the library.

### Smarter Singletons

The services an AZ module builds — its singleton classes — are constructed on the very same component entity system that Lumberyard leans on for in-game entities. The module just sets a system component on the system entity. Doing so sweeps away a great many of the singleton headaches legacy modules used to saddle you with.

Through the reflection system, Lumberyard Editor's GUI puts entity properties (those of gameplay components) before designers. Lumberyard does the same trick for system components, exposing their properties so you can adjust settings per game. And since a system component is fundamentally just like a gameplay component, you can [use the Project Configurator to edit the properties of system components](az-module-system-entities-configuring.md) in exactly the manner you'd tweak any in-game component's properties.

### Current Lumberyard AZ Modules

The [gems](az-module-gems.md) that ship with Lumberyard are every one built as AZ modules. On top of those, there are two AZ modules that aren't built as Gems.

### LmbrCentral

`LmbrCentral` holds components that wrap up functionality from legacy modules. The `MeshComponent`, for example, leans on `IRenderNode` behind the scenes. `LmbrCentral` is used by game applications.

### LmbrCentralEditor

Components can carry editor-specific implementations that tie into technology the game runtime environment doesn't have. For that reason a separate module, `LmbrCentralEditor`, is used by Lumberyard Editor. It bundles all the code from `LmbrCentral`, plus code meant only for use in tools. The `LmbrCentralEditor` module isn't for use in standalone game applications.

## Step 6: Building Component Mode

### Step 6: Building Component Mode

The procedure below has you build the editor, which is what lets your changes show up inside Lumberyard Editor.

**To build Component Mode**

1. Navigate to the `lumberyard_version\dev\Gems\LmbrCentral\Code` directory.

1. In a text editor, open the `lmbrcentral_editor.waf_files.waf` file.

1. Locate the `"Source/Rendering":` section and drop in the files you authored for a Component Mode.
**Example**

```
   "Source/Rendering/EditorPointLightComponent.h",
   "Source/Rendering/EditorPointLightComponent.cpp",
   "Source/Rendering/EditorPointLightComponentMode.h",
   "Source/Rendering/EditorPointLightComponentMode.cpp",
   ```

1. Save the file.

1. Navigate to the `lumberyard_version/dev` directory.

1. From a command-line window, type the commands below to build the editor.

```
   lmbr_waf configure
   ```

```
   lmbr_waf build_win_x64_vs2017_profile -p all
   ```

1. Once the build finishes successfully, launch Lumberyard Editor and either open or make a level.

1. Within the viewport, spawn an entity, give it the **Point Light** component, and then do one of these:
   + Double-click the entity
   + In the **Entity Inspector**, choose **Edit**
![[Component Mode appears in the Entity Inspector in Lumberyard.]](programmers-guide-component-mode-2.png)

1. Edit your component directly in the viewport. Grabbing the manipulator on the **Point Light** component lets you resize the lit area's radius.

1. Once you're finished, choose **Done**.
