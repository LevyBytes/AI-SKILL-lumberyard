# Editor Components: Macro, The DisplayEntityViewport Method, The BuildGameEntity Method

<a id="source-macro"></a> <a id="source-the-displayentityviewport-method"></a> <a id="source-the-buildgameentity-method"></a>

Inside its class definition, every editor component has to declare the `AZ_EDITOR_COMPONENT` macro. Two arguments go into the macro:

1. The component type name.

1. A unique UUID. Any UUID generator will do for producing the value. In Visual Studio, you reach this through **Tools**, **Create GUID**. Choose the **Registry Format** setting, then copy and paste the value it produces.

Here is a sample `AZ_EDITOR_COMPONENT` macro.

```
AZ_EDITOR_COMPONENT(MyEditorComponent, "{5034A7F3-63DB-4298-83AA-915AB23EFEA0}");
```

**Note**
A handful of Lumberyard editor components name `AzToolsFramework::Components::EditorComponentBase` as their base class yet reach for the `AZ_COMPONENT` macro rather than `AZ_EDITOR_COMPONENT`, as shown below.

```
AZ_COMPONENT(EditorMannequinComponent, "{C5E08FE6-E1FC-4080-A053-2C65A667FE82}", AzToolsFramework::Components::EditorComponentBase);
```

### The DisplayEntityViewport Method

When you want debug visuals drawn in the viewport for one particular entity, implement the `AzFramework::EntityDebugDisplayEventBus` interface's `DisplayEntityViewport` method. Put your custom edit-time primitive visualization code here.

```
#include <AzFramework/Entity/EntityDebugDisplayBus.h>
...
void DisplayEntityViewport(const AzFramework::ViewportInfo& viewportInfo, AzFramework::DebugDisplayRequests& debugDisplay) override;
```

****

| Parameter | Description |
| --- | --- |
| viewportInfo | Determines information such as camera position. |
| debugDisplay | Contains the interface for debug draw or display commands. |

lala

### The BuildGameEntity Method

Found in `EditorComponentBase.h`, the `BuildGameEntity` method handles turning an editor component into a runtime component. Override it as shown below.

```
#include <AzToolsFramework/ToolsComponents/EditorComponentBase.h>
...
void BuildGameEntity(AZ::Entity* gameEntity) override;
```

A standard `BuildGameEntity` implementation typically does the following:

1. Build a runtime component out of the editor component on the given `gameEntity`.

1. Move the editor component's configuration data over into the runtime component.

1. Attach the runtime component to the `gameEntity` that was passed in.

From here, the runtime component serializes the `gameEntity` and reloads it, yielding a fresh, clean version of the runtime entities.

Prerequisites: [owning section or bus context](sample-editor-component.md).
