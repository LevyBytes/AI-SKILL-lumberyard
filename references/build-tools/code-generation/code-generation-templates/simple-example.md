# Code Generation Templates: Code Generation Templates, Simple Example

<a id="source-code-generation-templates"></a> <a id="source-code-generation-templates-1"></a> <a id="source-simple-example"></a>

****

| --- |
| AZ Code Generator is in preview release and is subject to change. |

To render its output, AZ Code Generator turns to the [Jinja2] template engine for Python. Jinja produces plain text into which variable and logic statements are embedded.

Jinja templates aim to stay highly readable and to echo the layout of whatever output you want; processing runs from top to bottom. Whatever text lives outside a control block in the template passes straight through to the output.

Below are a few example templates. Should you want more on building Jinja templates, see the [Jinja Template Designer Documentation].

**Topics**
+ [Simple Example](simple-example.md)
+ [Complex Example](complex-example.md)
+ [Template Data](template-data.md)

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
