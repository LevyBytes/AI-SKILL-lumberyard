# Step 2 Add A Componentmodedelegate, Editing Component Properties

> Lumberyard VFX, Particles, and Rendering reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Step 2: Add a ComponentModeDelegate; Editing Component Properties.

## Step 2: Add a ComponentModeDelegate

### Step 2: Add a ComponentModeDelegate

To bring this capability to the **Point Light** component, you need to update the component so it can recognize when editing is meant to begin and take charge of creating a Component Mode. The way to do that is to add a new type, a `ComponentModeDelegate`, to the component you already have.

**To add a ComponentModeDelegate**

1. Browse to the `EditorPointLightComponent.h` file and open it in a text editor.

1. Add the `ComponentModeDelegate`.
**Example EditorPointLightComponent.h**

------
#### [ Before ]

```
   #pragma once

#include "EditorLightComponent.h"

namespace LmbrCentral
   {
       /*!
        * In-editor Point Light component.
        * Handles previewing and activating lights in the editor.
        */
       class EditorPointLightComponent
           : public EditorLightComponent
       {
       public:
           AZ_COMPONENT(EditorPointLightComponent, "{00818135-138D-42AD-8657-FF3FD38D9E7A}", AzToolsFramework::Components::EditorComponentBase);

static void Reflect(AZ::ReflectContext* context);

void Init() override;

protected:
           const char* GetLightTypeText() const override
           {
               return "Point Light";
           }
       };
   } // namespace LmbrCentral
   ```

------
#### [ After ]

The code changes are below.

```
   #pragma once

#include "EditorLightComponent.h"

// BEGIN ADD
   #include <AzToolsFramework/ComponentMode/ComponentModeDelegate.h>
   // END ADD

namespace LmbrCentral
   {
       /**
        * In-editor Point Light component.
        * Handles previewing and activating lights in the editor.
        */
       class EditorPointLightComponent
           : public EditorLightComponent
       {
       public:
           AZ_COMPONENT(EditorPointLightComponent, "{00818135-138D-42AD-8657-FF3FD38D9E7A}", AzToolsFramework::Components::EditorComponentBase);

static void Reflect(AZ::ReflectContext* context);

void Init() override;
           // BEGIN ADD
           void Activate() override;
           void Deactivate() override;
           // END ADD

protected:
           const char* GetLightTypeText() const override
           {
               return "Point Light";
           }

// BEGIN ADD
           using ComponentModeDelegate = AzToolsFramework::ComponentModeFramework::ComponentModeDelegate;
           ComponentModeDelegate m_componentModeDelegate; ///< Responsible for detecting ComponentMode activation
                                                          ///< and creating a concrete ComponentMode(s).
           /// END ADD
       };
   } // namespace LmbrCentral
   ```

------

Here, an `#include` brings in `ComponentModeDelegate.h`, and that's where you add the file as a member. The `using` declaration trims down how long the `m_componentDelegate` definition has to be. The revised file also gives the component `Activate` and `Deactivate` member functions.

1. Save the file.

With the `EditorPointLightComponent.h` file updated, your next task is to edit the `EditorPointLightComponent.cpp` implementation file.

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
       EditorPointLightComponent, /*EditorPointLightComponentMode*/>(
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

These edits let you double-click in the viewport to select a component. You implement the `EditorComponentSelectionRequestBus` later, in [Step 5: Handle Selection in the Viewport](handling-selection-viewport.md).

For examples, see the `EditorBaseShapeComponent.h` and `EditorSplineComponent.h` files.

1. Add the code below to disconnect the `ComponentModeDelegate` once the `EditorComponent` is deactivated.

```
   m_componentModeDelegate.Disconnect();
   ```

This makes sure the `ComponentModeDelegate` detaches from the various EBuses it joined during the `Activate` function.

**Example EditorPointLightComponent.cpp**
Your code should resemble the following.

```
#include "LmbrCentral_precompiled.h"
#include "EditorPointLightComponent.h"

#include <AzCore/Serialization/SerializeContext.h>
#include <AzCore/Serialization/EditContext.h>
#include <AzCore/RTTI/BehaviorContext.h>

namespace LmbrCentral
{
    void EditorPointLightComponent::Reflect(AZ::ReflectContext* context)
    {
        if (auto serializeContext = azrtti_cast<AZ::SerializeContext*>(context))
        {
            serializeContext->Class<EditorPointLightComponent, EditorLightComponent>()
                ->Version(1)
                ;

if (AZ::EditContext* editContext = serializeContext->GetEditContext())
            {
                editContext->Class<EditorPointLightComponent>(
                    "Point Light", "The Point Light component allows an entity to create a point of light")
                    ->ClassElement(AZ::Edit::ClassElements::EditorData, "")
                        ->Attribute(AZ::Edit::Attributes::Category, "Rendering")
                        ->Attribute(AZ::Edit::Attributes::Icon, "Editor/Icons/Components/PointLight.png")
                        ->Attribute(AZ::Edit::Attributes::ViewportIcon, "Editor/Icons/Components/Viewport/PointLight.png")
                        ->Attribute(AZ::Edit::Attributes::AppearsInAddComponentMenu, AZ_CRC("Game", 0x232b318c))
                        ->Attribute(AZ::Edit::Attributes::AutoExpand, true)
                        ->Attribute(AZ::Edit::Attributes::Visibility, AZ::Edit::PropertyVisibility::ShowChildrenOnly)
                        ->Attribute(AZ::Edit::Attributes::HelpPageURL, "https://docs.aws.amazon.com/lumberyard/latest/userguide/component-point-light.html")
                        ;
            }
        }

if (auto behaviorContext = azrtti_cast<AZ::BehaviorContext*>(context))
        {
            behaviorContext->Class<EditorPointLightComponent>()->RequestBus("EditorPointLightComponentBus");
        }
    }

void EditorPointLightComponent::Init()
    {
        SetLightType(EditorLightConfiguration::LightType::Point);
        EditorLightComponent::Init();
    }
} // namespace LmbrCentral
```

```
#include "LmbrCentral_precompiled.h"
#include "EditorPointLightComponent.h"
// BEGIN ADD
// #include "EditorPointLightComponentMode.h"
// END ADD

#include <AzCore/Serialization/SerializeContext.h>
#include <AzCore/Serialization/EditContext.h>
#include <AzCore/RTTI/BehaviorContext.h>

namespace LmbrCentral
{
    void EditorPointLightComponent::Reflect(AZ::ReflectContext* context)
    {
        if (auto serializeContext = azrtti_cast<AZ::SerializeContext*>(context))
        {
            serializeContext->Class<EditorPointLightComponent, EditorLightComponent>()
                ->Version(1)
                // BEGIN ADD
                ->Field("ComponentMode", &EditorPointLightComponent::m_componentModeDelegate)
                // END ADD
                ;

if (AZ::EditContext* editContext = serializeContext->GetEditContext())
            {
                editContext->Class<EditorPointLightComponent>(
                    "Point Light", "The Point Light component allows an entity to create a point of light")
                    ->ClassElement(AZ::Edit::ClassElements::EditorData, "")
                        ->Attribute(AZ::Edit::Attributes::Category, "Rendering")
                        ->Attribute(AZ::Edit::Attributes::Icon, "Editor/Icons/Components/PointLight.png")
                        ->Attribute(AZ::Edit::Attributes::ViewportIcon, "Editor/Icons/Components/Viewport/PointLight.png")
                        ->Attribute(AZ::Edit::Attributes::AppearsInAddComponentMenu, AZ_CRC("Game", 0x232b318c))
                        ->Attribute(AZ::Edit::Attributes::AutoExpand, true)
                        ->Attribute(AZ::Edit::Attributes::Visibility, AZ::Edit::PropertyVisibility::ShowChildrenOnly)
                        ->Attribute(AZ::Edit::Attributes::HelpPageURL, "https://docs.aws.amazon.com/lumberyard/latest/userguide/component-point-light.html")
                    // BEGIN ADD
                    ->DataElement(AZ::Edit::UIHandlers::Default, &EditorPointLightComponent::m_componentModeDelegate, "Component Mode", "Point Light Component Mode")
                        ->Attribute(AZ::Edit::Attributes::Visibility, AZ::Edit::PropertyVisibility::ShowChildrenOnly)
                    // END ADD
                        ;
            }
        }

if (auto behaviorContext = azrtti_cast<AZ::BehaviorContext*>(context))
        {
            behaviorContext->Class<EditorPointLightComponent>()->RequestBus("EditorPointLightComponentBus");
        }
    }

void EditorPointLightComponent::Init()
    {
        SetLightType(EditorLightConfiguration::LightType::Point);
        EditorLightComponent::Init();
    }

// BEGIN ADD
    void EditorPointLightComponent::Activate()
    {
        EditorLightComponent::Activate();
        // m_componentModeDelegate.ConnectWithSingleComponentMode <
        //    EditorPointLightComponent, EditorPointLightComponentMode>(
        //        AZ::EntityComponentIdPair(GetEntityId(), GetId()), nullptr);
    }

void EditorPointLightComponent::Deactivate()
    {
        // m_componentModeDelegate.Disconnect();
        EditorLightComponent::Deactivate();
    }
    // END ADD
} // namespace LmbrCentral
```

## Editing Component Properties

### Editing Component Properties

Your components' properties are editable, for instance swapping out the mesh asset file on the **Mesh** component.

**To edit component properties**

1. In the **Entity Outliner** or the viewport, select the entity.

1. In the **Entity Inspector**, select the component and edit its properties.

1. Press **Ctrl+Z** to undo a property change, and **Ctrl+Shift+Z** to redo it.

1. To work on several entities together, select the ones you want and apply your edits. Whatever you change on the first entity carries over to every selected entity.

**Note**
When your entity belongs to a slice instance, any property you change from the source slice asset turns orange in the **Entity Inspector**.
To save a change to a slice, see [Modifying a Slice and Saving Changes](component-slice-push-changes.md)
To revert an override, see [Reverting and Forcing Overrides](component-slice-override.md)
For more information about slices, see [Working with Slices](component-slices.md).

### Copying and Pasting Asset References

The **Entity Inspector** lets you lift an asset reference off one component and drop it onto another. Assets you can copy include scripts, mesh assets, particle effect libraries, cubemap assets, and more.

**To copy and paste an asset reference**

1. In the **Entity Inspector**, select the component and right-click the asset reference field.

1. Choose **Copy asset reference**.

1. Select another component, right-click the asset reference field, and choose **Paste asset reference**.

### Creating Custom Component Help Topics

When you've built components of your own, you can aim the component header's help icon at documentation you wrote.

To set that up, add the `HelpPageURL` attribute to your component reflection.

For example:

```
Attribute(AZ::Edit::Attributes::HelpPageURL, "https://docs.aws.amazon.com/lumberyard/latest/userguide/component-comment.html")
```
