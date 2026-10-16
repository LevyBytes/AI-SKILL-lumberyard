# Python Editor Bindings Gem Examples

<a id="source-python-editor-bindings-gem-examples"></a> <a id="source-python-editor-bindings-gem-examples-1"></a> <a id="source-level-management"></a> <a id="source-editor-timing"></a> <a id="source-entitites"></a> <a id="source-entity-ids"></a>

An API powers the Python Editor Bindings, reaching through to the Editor's C++ implementation and using the Lumberyard event bus (Ebus) to pass messages between scripts and the editor. This reference walks through using the editor bindings API for jobs like working with components, entities, and properties.

**Contents**
+ [Level management](level-management.md)
+ [Editor timing](level-management.md)
+ [Entitites](level-management.md)
  + [Entity IDs](level-management.md)
  + [Entity operations and Ebus interfaces](entity-operations-and-ebus-interfaces.md)
  + [Entity search](entity-search.md)
  + [Entity notifications](entity-notifications.md)
+ [Component management](entity-notifications.md)
  + [Component type events](component-type-events.md)
  + [Component usage events](component-usage-events.md)
  + [Component control events](component-control-events.md)
+ [Component property events](component-property-events.md)
+ [Editing properties](editing-properties.md)
  + [Property containers](property-containers.md)
+ [Asset management](asset-management.md)

### Level management

These functions handle loading, creating, and saving levels. A level has to be loaded in the editor before the other editor binding APIs will work.

```
# opens a level with a user prompt
azlmbr.legacy.general.open_level(strLevelName)  

# opens a level without prompting the user (better for automation)
azlmbr.legacy.general.open_level_no_prompt(strLevelName)   

# creates a level with the parameters of 'levelName', 'resolution', 'unitSize' and 'bUseTerrain'
azlmbr.legacy.general.create_level(levelName, resolution, unitSize,bUseTerrain)

# same as create_level() but no prompts
azlmbr.legacy.general.create_level_no_prompt(levelName, resolution, unitSize,bUseTerrain)

# saves the current level
azlmbr.legacy.general.save_level()
```

### Editor timing

Now and then a script has to pause one editor action while another finishes, such as a level loading. Instead of the built-in Python delay methods, reach for these editor binding APIs.

```
# enables/disables idle processing for the Editor
azlmbr.legacy.general.idle_enable(boolValue)

# Returns whether or not idle processing is enabled for the Editor
azlmbr.legacy.general.is_idle_enabled()

# waits idling for a given seconds
azlmbr.legacy.general.idle_wait(floatSeconds)
```

### Entitites

With the API you can add entities to and remove them from a level's root entity, fetch and compare entity IDs, and search for entities.

### Entity IDs

The `azlmbr.entity.EntityId` class is what you use to point at entity instances, properties, and the entity tree.

```
# returnsTrue if the entity ID is valid
entityId.IsValid()

# returns string representation of an entity ID
entityId.ToString()

# returns True if both entity IDs
entityId.Equal(otherEntityId)
```
