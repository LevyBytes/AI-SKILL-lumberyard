# Custom Code Generator Annotations: Generated Code Injection Example

<a id="source-generated-code-injection-example"></a>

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
};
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


Prerequisites: [owning Custom Code Generator Annotations context](reference-annotations.md).
