# Python Editor Bindings Gem Examples: Component type events

<a id="source-component-type-events"></a>

Creating, using, or controlling component instances through the API takes IDs. Pull component IDs with these Ebus events:

```
# azlmbr.editor.EditorComponentAPIBus Broadcast events

# Finds the component ids from their type names
# input: list of strings of type names
# output: (list of component type IDs)
'FindComponentTypeIds'

# Finds the component names from their type ids
# input: list of component type IDs
# output: (list of strings) of type names
'FindComponentTypeNames'

# Returns the full list of names for all components that can be created with the EditorComponent API
# input: N/A
# output: (list of strings) of the known component type names
'BuildComponentTypeNameList'
```

**Example usage**:

```
import azlmbr.bus as bus

# Generate list of component type names
componentList = azlmbr.editor.EditorComponentAPIBus(bus.Broadcast, 'BuildComponentTypeNameList')

# Get component types for 'Mesh' and 'Comment'
typeIdList = azlmbr.editor.EditorComponentAPIBus(bus.Broadcast, 'FindComponentTypeIds', ["Mesh", "Comment"])

# Get component type names from component type IDs
typeNameList = azlmbr.editor.EditorComponentAPIBus(bus.Broadcast, 'FindComponentTypeNames', typeIdsList)
```


Prerequisites: [owning Python Editor Bindings Gem Examples context](level-management.md).
