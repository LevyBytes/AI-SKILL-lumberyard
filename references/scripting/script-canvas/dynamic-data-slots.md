# Dynamic Data Slots: Dynamic Data Slots, Important Notes about Groups, Chained Dynamic Types, Adding Dynamic Data Slots Programmatically

<a id="source-dynamic-data-slots"></a> <a id="source-dynamic-data-slots-1"></a> <a id="source-important-notes-about-groups"></a> <a id="source-chained-dynamic-types"></a> <a id="source-adding-dynamic-data-slots-programmatically"></a>

Some nodes need to accept more than one input type — the **Lerp Between** node, for instance, works with both numbers and vector objects. Rather than multiply the node count, you can reach for dynamic data slots, which let one node cope with several data types while still letting you restrict which types may connect.

Adding a `DynamicDataSlot` to any node is a matter of applying the `ScriptCanvas_DynamicDataSlot` tag, as the next example demonstrates.

```
ScriptCanvas_DynamicDataSlot(ScriptCanvas::DynamicDataType::Value,
                             ScriptCanvas::ConnectionType::Output,
                             ScriptCanvas_DynamicDataSlot::Name("Step", "The value of the current step of the lerp.")
                             ScriptCanvas_DynamicDataSlot::DynamicGroup("LerpGroup")
                             ScriptCanvas_DynamicDataSlot::RestrictedTypeContractTag({ Data::Type::Number(), Data::Type::Vector2(), Data::Type::Vector3(), Data::Type::Vector4() })
                            )
```

These are the code gen attributes that come with the `ScriptCanvas_DynamicDataSlot` tag:

****

| Attribute | Description |
| --- | --- |
| DynamicDataType | Lets you name a macro category of dynamic typing information. The supported values for DynamicDataType are: `Container` (maps or arrays of any data type), `Value` (any value that is not a map or array) and `Any` (any `Container` or `Value` type). |
| DynamicGroup | Ties a set of dynamically typed slots together, so that once any one slot takes a type, every slot in the group adopts it too. Handy when passthrough values or operands all need to land on a single common type. |
| RestrictedTypeContractTag | Limits which data types the dynamically typed slot will take. Its argument is a list of the data types that are allowed. |

### Important Notes about Groups

As far as contract restrictions go, the slots in a group behave as one unit. The moment one slot disallows a type, none of the slots in that group will accept it either. That happens because connection types propagate across every member of a group and across every group joined to it. The same holds for dynamic data slots wired directly to one another, as well as any connected dynamic data slots that aren't grouped.

### Chained Dynamic Types

Connect two dynamic types and the receiving slot inherits both the data type and the restrictions of the slot feeding it.

**Example**

Illustration: Create a dynamically chained node. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-custom-nodes-dynamic-data.md)).

Much like dynamic groups, any two dynamically typed nodes that get linked end up sharing the same restrictions — node-group restrictions included. Beyond that, the slots stay as unrestricted as they can; until some display type pins a type onto a set of dynamically typed slots, those slots stay untyped.

### Adding Dynamic Data Slots Programmatically

Dynamic slots can also be added in code. Describe the slot with `DynamicDataSlotConfiguration`, then hand it to the generic `AddSlot` method, as shown below.

```
SlotId MyNode::AddDynamicSlot(AZStd::string_view name, AZStd::string_view toolTip, ConnectionType connectionType)
{
    DynamicDataSlotConfiguration slotConfiguration;
 
    // Generic Slot Configuration
    slotConfiguration.m_name = name;
    slotConfiguration.m_toolTip = toolTip;
    slotConfiguration.SetConnectionType(connectionType);
    slotConfiguration.m_addUniqueSlotByNameAndType = false;
      
    // Contract Descs provides a list of contracts that must be satisfied for a connection to be accepted to this slot.
    //slotConfiguration.m_contractDescs.push_back(TypeRestriction);
 
    // DynamicDataSlot Specific Configurations
    slotConfiguration.m_dynamicGroup = "DynamicDataGroup";
    slotConfiguration.m_dynamicDataType = DynamicDataType::Value;
    ////
 
    return AddSlot(slotConfiguration);
}
```

For background on `DynamicGroup` and `DynamicDataType`, consult the `ScriptCanvas_DynamicDataSlot` attributes table presented earlier in this topic.
