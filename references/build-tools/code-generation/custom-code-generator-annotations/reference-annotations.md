# Custom Code Generator Annotations

<a id="source-custom-code-generator-annotations-automating-boilerplate-with-az-code-generator"></a> <a id="source-overview"></a> <a id="source-custom-code-generator-annotations"></a> <a id="source-custom-code-generator-annotations-1"></a> <a id="source-reference-annotations"></a> <a id="source-helper-macros"></a> <a id="source-azcg_createannotation"></a> <a id="source-azcg_createargumentannotation"></a> <a id="source-example-annotations"></a>

****

| --- |
| AZ Code Generator is in preview release and is subject to change. |

Feeding extra data to your template driver is a matter of attaching annotations and tags onto your source code.

**Topics**
+ [Reference Annotations](reference-annotations.md)
+ [Helper Macros](reference-annotations.md)
+ [Example Annotations](reference-annotations.md)

### Reference Annotations

As you write custom code generator annotations, a good move is to look for examples among the annotations already present in the `dev/Code/Framework/AZCore/AZCore/Preprocessor/CodeGen.h` file. Those existing annotations lean on macros heavily, working around the fact that C++ has no proper annotation support.

Clang offers an `annotate` attribute readable at parse time. Using the helper macros provided, you can build new annotations, like the following.

```
__attribute__((annotate("<Some string here>")))
```

A macro wraps this attribute and turns its contents into strings the AZ Code Generator utility can parse.

### Helper Macros

For annotations, AZ Code Generator ships two helper macros: `AZCG_CreateAnnotation` and `AZCG_CreateArgumentAnnotation`.

### `AZCG_C`reateAnnotation

At its core, `AZCG_CreateAnnotation` is the macro that exposes the underlying Clang `annotate` attribute. Its definition follows.

```
// AZCG_CreateAnnotation
#define AZCG_CreateAnnotation(annotation) __attribute__((annotate(annotation)))
```

Whatever argument you hand `AZCG_CreateAnnotation` has to be a string.

### `AZCG_C`reateArgumentAnnotation

Annotation macros commonly reach for the `AZCG_CreateArgumentAnnotation` macro. Its definition follows.

```
// AZCG_CreateArgumentAnnotation
#define AZCG_CreateArgumentAnnotation AZCG_CreateAnnotation(AZ_STRINGIZE(annotation_name) "(" AZ_STRINGIZE((__VA_ARGS__)) ")")
```

The `AZCG_CreateArgumentAnnotation` macro takes an `annotation_name` argument plus any number of variable arguments. Whatever you pass to the variable arguments gets collapsed down into one string for the AZ Code Generator to parse.

### Example Annotations

Some example annotations appear in this section. The first forwards its arguments to the underlying macro, the second drops an annotation within a class, and the third feeds code back into the file it originated from.
