# Python Editor Bindings Gem Examples: Entity operations and Ebus interfaces

<a id="source-entity-operations-and-ebus-interfaces"></a>

Managing Editor entities runs through three main EBus interfaces:
+  `azlmbr.editor.ToolsApplicationRequestBus`: Used to create and delete Editor entities
+  `azlmbr.editor.EditorEntityInfoRequestBus`: Used to access Entity values
+  `azlmbr.editor.EditorEntityAPIBus`: Used to mutate Entity values

**Example usage**:

```
# Create a new Entity at the root level
rootEntityId = azlmbr.editor.ToolsApplicationRequestBus(azlmbr.bus.Broadcast, 'CreateNewEntity', EntityId())

# Create a new Entity parented to the parent Entity
childEntityId = azlmbr.editor.ToolsApplicationRequestBus(azlmbr.bus.Broadcast, 'CreateNewEntity', rootEntityId)

# Delete the entity
azlmbr.editor.ToolsApplicationRequestBus(azlmbr.bus.Broadcast, 'DeleteEntityById', childEntityId)

# Delete the root Entity we created and all its children
azlmbr.editor.ToolsApplicationRequestBus(azlmbr.bus.Broadcast, 'DeleteEntityAndAllDescendants', rootEntityId)

# Get current name
name = azlmbr.editor.EditorEntityInfoRequestBus(azlmbr.bus.Event, 'GetName', entityId);

# Set a new name
azlmbr.editor.EditorEntityAPIBus(azlmbr.bus.Event, 'SetName', entityId, "MyName")

# get the parent ID of this EntityID
getId = azlmbr.editor.EditorEntityInfoRequestBus(azlmbr.bus.Event, 'GetParent', childId);
```


Prerequisites: [owning Python Editor Bindings Gem Examples context](level-management.md).
