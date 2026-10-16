# Using EBuses in Lua: Communicating with Components Attached to Other Entities

<a id="source-communicating-with-components-attached-to-other-entities"></a>

Events and handlers can also reach components sitting on different entities. The next example names a parent entity in the properties table and asks for its transform, which lets the script copy another entity's transform onto itself.

```
local ParentScriptSample = {
    Properties = {
        ParentEntity = {default = EntityId()}
    }
}

function ParentScriptSample:OnActivate()
    if self.Properties.ParentEntity:IsValid() then
        self.entityBusHandler = EntityBus.Connect(self, self.Properties.ParentEntity)
    end
end

function ParentScriptSample:OnEntityActivated()
    local parentTransform = TransformBus.Event.GetLocalTM(self.Properties.ParentEntity)
    TransformBus.Event.SetLocalTM(self.entityId, parentTransform)
end

return ParentScriptSample
```

**Important**
When a Lua script bound to one entity must pull data from a second entity, have that script subscribe to the target entity's `OnEntityActivated` event. Hold off on requesting the data until the target entity has activated; request it sooner and your script may come back with nil.


Prerequisites: [owning section or bus context](order-of-component-activation.md).
