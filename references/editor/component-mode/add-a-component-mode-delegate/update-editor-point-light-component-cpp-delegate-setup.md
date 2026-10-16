# Step 2: Add a ComponentModeDelegate: Update EditorPointLightComponent.cpp delegate setup



**To update the EditorPointLightComponent.cpp**

1. Open the `EditorPointLightComponent.cpp` file in a text editor.

1. Add an `#include` for the Component Mode you haven't written yet, then comment the change out. This will become the `EditorPointLightComponentMode.h` file.

```
   // #include "EditorPointLightComponentMode.h"
```

1. Serialize the `m_componentModeDelegate` member so that it is exposed to the `EditContext`.

```
   ->Field("ComponentMode", &EditorPointLightComponent::m_componentModeDelegate)
```

1. Make the following changes so that the `ComponentModeDelegate` shows up in the **Entity Inspector**. This is what puts the **Edit** button on the **Point Light** component.

```
   ->DataElement(AZ::Edit::UIHandlers::Default, &EditorPointLightComponent::m_componentModeDelegate, "Component Mode", "Point Light Component Mode")
       ->Attribute(AZ::Edit::Attributes::Visibility, AZ::Edit::PropertyVisibility::ShowChildrenOnly)
```
**Tip**
The `Attribute` keeps the **Edit** button inline rather than letting it nest inside the `ComponentModeDelegate` class/struct.

1. Within the `Activate` call, drop in the following code.

```
   m_componentModeDelegate.ConnectWithSingleComponentMode <
       EditorPointLightComponent, EditorPointLightComponentMode>(
           AZ::EntityComponentIdPair(GetEntityId(), GetId()), nullptr);
```

1. The `ConnectWithSingleComponentMode` helper covers the most common situation, adding a single Component Mode. Under the hood it wraps a richer API that can bring up several Component Modes at once.

For an example, look at the `EditorTubeShapeComponent.h` file.

1. Name the component type along with the Component Mode itself.
**Note**
Those template parameters make connecting and instantiating Component Modes generic. For details, see the `CreateComponentModeBuilder.h` file and its `AddComponentModes` function.

1. Name the `EntityId` the component is attached to as well as the `ComponentId`.
**Note**
Addressing an EBus by the `EntityId` and `ComponentId` pair (rather than the `EntityId` alone) is possible, though it's rarely needed. On its own a `ComponentId` isn't necessarily unique, but paired with an `EntityId` it lets you single out one specific component on an entity. That comes in handy when an entity carries several components of the same type.

1. The last argument here is a `nullptr`, standing in for an `EditorComponentSelectionRequestBus::Handler`. To make use of that handler, the `EditorComponent` has to implement the `EditorComponentSelectionRequestsBus`. Had the EBus been implemented, you could pass `'this'` here instead; but since you haven't gotten to that yet, leave it as `nullptr` for now.

These edits let you double-click in the viewport to select a component. You implement the `EditorComponentSelectionRequestBus` later, in [Step 5: Handle Selection in the Viewport](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/handling-selection-viewport.md).

For examples, see the `EditorBaseShapeComponent.h` and `EditorSplineComponent.h` files.

1. Add the code below to disconnect the `ComponentModeDelegate` once the `EditorComponent` is deactivated.

```
   m_componentModeDelegate.Disconnect();
```

This makes sure the `ComponentModeDelegate` detaches from the various EBuses it joined during the `Activate` function.


Prerequisites: [owning Step 2: Add a ComponentModeDelegate context](before.md), [complete Component Mode workflow setup](before.md).
