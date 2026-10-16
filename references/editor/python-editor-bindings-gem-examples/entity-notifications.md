# Python Editor Bindings Gem Examples: Entity notifications, Component management

<a id="source-entity-notifications"></a> <a id="source-component-management"></a>

Editor entity events can be captured with the `EditorEntityContextNotificationBus` handler. You can wire callbacks to the entity management event names `OnEditorEntityCreated` and `OnEditorEntityDeleted`, and the callback receives a tuple of data carried by the events.

```
# The events
"OnEditorEntityCreated" # returns when an entity is created in the Editor
"OnEditorEntityDeleted" # returns when an entity is destroyed in the Editor
```

**Example usage**:

```
# assumes a level has been opened or created
import azlmbr.bus as bus
import azlmbr.editor as editor
from azlmbr.entity import EntityId

createdEntityIds = [] # to capture created entites

def onEditorEntityCreated(parameters):
    global createdEntityIds
    entityId = parameters[0]
    createdEntityIds.append(entityId)

def onEditorEntityDeleted(parameters):
    global createdEntityIds
    deletedEntityId = parameters[0]
    for entityId in createdEntityIds:
        if (entityId.Equal(deletedEntityId)):
            createdEntityIds.remove(entityId)
            break

# Listen for notifications when entities are created/deleted
handler = editor.EditorEntityContextNotificationBusHandler()
handler.connect() # connects to a Singleton bus handler
handler.add_callback('OnEditorEntityCreated', onEditorEntityCreated)
handler.add_callback('OnEditorEntityDeleted', onEditorEntityDeleted)

# Create new Editor Entity
editor.ToolsApplicationRequestBus(bus.Broadcast, 'CreateNewEntity', EntityId())
```

### Component management

The component system, through the `azlmbr.editor.EditorComponentAPIBus` bus, adds components to and removes them from existing entities.

**Note**
Components stay inactive while you're in editing mode. They go active only once the game is running inside the editor.


Prerequisites: [owning Python Editor Bindings Gem Examples context](level-management.md).
