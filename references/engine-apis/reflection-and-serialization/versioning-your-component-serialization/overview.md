# Versioning your Component Serialization

<a id="source-versioning-your-component-serialization-fastnoise-gradient-high-quality-shadow-creating-nested-slices"></a> <a id="source-overview"></a> <a id="source-versioning-your-component-serialization"></a> <a id="source-versioning-your-component-serialization-1"></a>

Over time, shifting requirements, code, and data layouts can force you to revise how you reflect data. The trouble is that altering serialized data risks creating incompatibilities. You keep compatibility under control by bumping a version number on your serialized data structures. Taking that route lets you validate during serialization, confirming that what is being read lines up with the format the reflection system expects. Whenever a reflected field changes, the recommended practice is to raise the version number of the serialized data.

Specifying a version number for the serialization context looks like the code below.

```
serializeContext->Class<SerializedStruct>()
    ->Version(1)
```

Converting serialized data to a newer version reliably takes deliberate planning. Lean on the sections that follow to guide that planning.
+ [Version Converters](version-converters.md)
+ [Upgrade Class Builders](version-converters.md)
+ [Deprecation](deprecation.md)

**Important**
Should you have moved to Lumberyard v1.23 or newer from an earlier Lumberyard release without yet converting your slice files into the new slice file format, the NameChange and TypeChange class builders stay off-limits until you run those files through the Slice Upgrade Pipeline. To learn more about that upgrade tool and its usage, see [Converting Slices with the Slice Upgrade Pipeline](../../../components/slices/converting-slices-with-the-slice-upgrade-pipeline/when-do-i-use-the-slice-upgrade-pipeline.md).

**Important**
On Lumberyard v1.22 or earlier, make a point of reviewing the key guidance in [Avoiding Data Loss when Serializing Component Data](../avoiding-data-loss-when-serializing-component-data/serialization-data-safety-through-version-1-22.md).
