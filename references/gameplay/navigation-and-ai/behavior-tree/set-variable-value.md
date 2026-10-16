# Behavior Tree: SetVariableValue

<a id="source-setvariablevalue"></a>

Sets the value associated with a variable.

**Parameters**
`AZ::Crc32 variableNameCrc`
bool `newValue`

**Return**
None

**Scriptable**
Yes

The following is an example of script using the **Request Bus Interface**.

```
local behaviortreescript =
{
    Properties =
    {
        Target = EntityId(),
    },
}
   
function behaviortreescript:OnActivate()
    BehaviorTreeComponentRequestBus.Event.StartBehaviorTree(self.entityId)
    BehaviorTreeComponentRequestBus.Event.SetVariableValue(self.entityId, Crc32("HasTarget"), self.Properties.Target:IsValid())
end
 
return behaviortreescript
```


Prerequisites: [owning section or bus context](component-properties.md).
