# Versioning your Component Serialization: Deprecation

<a id="source-deprecation"></a>

Deprecating a class name that was reflected earlier is another thing the serialization context handles. You deprecate a class with the `ClassDeprecate` method. Once a class is deprecated, any of its instances get quietly thrown away during load.

The use of the `ClassDeprecate` method appears in the example below.

```
serializeContext->ClassDeprecate("DeprecatedClass", "{893CA46E-6D1A-4D27-94F7-09E26DE5AE4B}"); 
```


Prerequisites: [owning section or bus context](overview.md).
