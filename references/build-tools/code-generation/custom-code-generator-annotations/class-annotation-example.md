# Custom Code Generator Annotations: Class Annotation Example

<a id="source-class-annotation-example"></a>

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
};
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


Prerequisites: [owning Custom Code Generator Annotations context](reference-annotations.md).
