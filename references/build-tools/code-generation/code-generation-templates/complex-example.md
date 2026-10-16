# Code Generation Templates: Complex Example

<a id="source-complex-example"></a>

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


Prerequisites: [owning Code Generation Templates context](simple-example.md).
