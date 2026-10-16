# Anatomy of a Slice

<a id="source-anatomy-of-a-slice"></a> <a id="source-anatomy-of-a-slice-1"></a> <a id="source-anatomy-of-a-slice-data-patch"></a> <a id="source-readable-xml-data-patch-format-v123"></a> <a id="source-hexadecimal-data-patch-format-v122-and-earlier"></a>

In the diagram below, an example slice A holds references to two other slices, B and C, and keeps two instances of each:

Illustration: Anatomy of an example slice ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/dynamic-slices-overview-anatomy.md)).

Every instance carries a data patch, which sits empty whenever no changes or overrides exist. Should slice A's instantiation of slice B differ from the source asset B, the data patch records exactly those differences. The next time slice A is instantiated, it brings along its slice B instances with those modifications already applied. Fields that were never overridden flow down through the hierarchy. Change a property value in the on-disk slice B asset, and the copy of B inside slice A picks up that change — provided the property for that instance wasn't already overridden in the instance's data patch.

Beyond holding references to other slices, a slice can carry any number of entities, from none upward. Such entities belong to that slice directly and don't come in by way of referenced slice instances. A slice isn't required to reference other slices at all. When a slice holds only its own original entities (the bottom box in the diagram) and references no other slices, it's known as a *leaf slice*.

Within a Lumberyard project, slice files carry the `".slice"` extension and are saved in an XML format.

### Anatomy of a Slice Data Patch

Whenever a slice references another slice and that reference gets overridden, the gap between the two is recorded in a data patch. Overrides range from the simple, like altering one field's value, to the more involved, like adding or removing whole components or entities. Exactly how the serialized data is laid out in a slice file comes down to which version of Lumberyard you're on.

### Readable XML Data Patch Format (v1.23+)

This data patch format makes component names, data types, and version details easy to spot. Seeing them no longer requires opening Lumberyard Editor. From the example below you can read off that:
+ The patch targets the `EditorCommentComponent`.
+ The component sits at version `1`.
+ An override is held on the `Configuration` field, carrying the value `"Test Override"`.
+ That field's type is `AZStd::string`.

```
<Class name="EditorCommentComponent" field="m_data" version="1" type="{5181117D-CD69-4C05-8804-C1FBE5F0C00F}">
    <Class name="EditorComponentBase" field="BaseClass1" version="1" type="{D5346BD4-7F20-444E-B370-327ACD03D4A0}">
        <Class name="AZ::Component" field="BaseClass1" type="{EDFCB2CF-F75D-43BE-B26B-F35821B29247}">
            <Class name="AZ::u64" field="Id" value="5131819312902549068" type="{D6597933-47CD-4FC8-B911-63F3E2B0993A}"/>
        </Class>
    </Class>
    <Class name="AZStd::string" field="Configuration" value="Test Override" type="{03AAAB3F-5C47-5A66-9EBC-D5FA4DB353C9}"/>
</Class>
```

**Note**
The Slice Upgrade Pipeline that arrived in Lumberyard v1.23 assists you in converting your slices over to this new format. For more on that upgrade tool and how to run it, see [Converting Slices with the Slice Upgrade Pipeline](converting-slices-with-the-slice-upgrade-pipeline/when-do-i-use-the-slice-upgrade-pipeline.md).

### Hexadecimal Data Patch Format (v1.22 and earlier)

The earlier data patch format serializes the data plus an address element from a binary stream, converting them into hexadecimal characters. Although this older version comes out shorter than the newer one, there's no way to tell by looking at it what data the patch actually holds.

```
<Class name="AddressType" field="value1" value="E564EC5000000000FFC1B4571E5634DCFDF548EE00000000F0F034C2DFE9535660EA016E00000000065EBCB500000000BF54BF3600000000" type="{90752F2D-CBD3-4EE9-9CDD-447E797C8408}"/>
<Class name="ByteStream" field="value2" value="00000000011C43DA906B7DEF4CA89790854106D3F983000000FF0000" type="{6F949CC5-24A4-4229-AC8B-C5E6C70E145E}"/>
```
