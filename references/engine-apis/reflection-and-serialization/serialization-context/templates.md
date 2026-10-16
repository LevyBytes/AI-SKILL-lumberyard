# Serialization Context: Templates

<a id="source-templates"></a>

For adding template support to the serialization context, data containers are the best route. The templates below carry a [metaclass] that implements the `IDataContainer` interface and serializes the templates.

```
AZStd::vector<T>
AZStd::basic_string<T>
AZStd::unique_ptr<T>
```


Prerequisites: [owning section or bus context](fields.md).
