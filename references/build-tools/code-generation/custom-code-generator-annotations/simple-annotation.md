# Custom Code Generator Annotations: Simple Annotation

<a id="source-simple-annotation"></a>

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
};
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


Prerequisites: [owning Custom Code Generator Annotations context](reference-annotations.md).
