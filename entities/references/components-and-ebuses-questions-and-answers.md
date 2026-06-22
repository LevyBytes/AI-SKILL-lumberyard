# Components And Ebuses Questions And Answers, Creating System Components, Editor Components

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Components and EBuses: Questions and Answers; Creating System Components; Editor Components.

## Components and EBuses: Questions and Answers

### Components and EBuses: Questions and Answers

What follows is a set of questions and answers about working with components and EBuses in Amazon Lumberyard.

**Q. Is it possible to mix Lumberyard's legacy object entity system with its newer component entity system? If so, what is the best practice?**
A. Turn on the legacy systems and the two can run alongside each other. That said, there is no formal machinery for making them cooperate the way most games would assume.

**Q. Are there combinations of components that should be avoided?**
A. As a rule, no. Bear in mind, though, that each component carries a modest resource cost. Where a simpler approach reaches the same goal, steer clear of stringing together long chains of components.

**Q. When should I make an editor component?**
A. Reach for one whenever you need editor-only behavior, or whenever the editor's data has to differ from the runtime's data. For more information, see [Editor Components](component-entity-system-pg-editor-components.md).

**Q. What is the best practice for a component to communicate with another component on the same entity? What if the component is on a different entity?**
A. Lean on EBuses for both raising events and watching for them. For more information, see [Working with the Event Bus (EBus) system](ebus-intro.md).

**Q. What is the best way to find component entities at runtime?**
A. Which technique fits depends on your situation. A few options are:
+ Adopt a convention where the [Tag](component-tag.md) component stamps tags onto particular kinds of entities. You then locate the entities you are after by their tags. Keep in mind that sweeping every entity in a sprawling world can be costly.
+ Build a custom component that subscribes to a fresh EBus for some event. When the time is right, fire that event so every entity can respond to it as needed.
+ Where a hard connection is feasible, use a component that holds an entity reference. From there, look the entity up directly by its ID at runtime.

**Q. What is the best way to group component entities?**
A. Because the [Entity Outliner](component-entity-outliner.md) in Lumberyard Editor lays entities out in a parent–child hierarchy, nest entities beneath a parent wherever you can. That gives you organization with context.

**Q. What are best practices for organizing and working with a large number of component entities in Lumberyard Editor?**
A. Lean on [slices](component-slices.md) for content that repeats, where it fits. Build a hierarchy of entities so that big groups are easy to collapse or hide in the Entity Outliner.

**Q. How should I decide whether to place code in a component constructor, in an `OnInit`, or in an `OnActivate` method?**
A. Apply these guidelines:
+ Constructor: Reserve it for base initialization. The constructor fires a single time, at the moment the class is created.
+ `OnInit`: Runs once only, after every component has been created. As with a constructor, keep an `OnInit` method to initialization code that is needed just once. In certain situations, however, `OnInit` suits late binding or late initialization better.
+ `OnActivate`: Reach for this function for anything that must be set up or initialized each time the entity activates. How often an entity activates varies with editor or game logic and with whatever actions take place. This routinely covers chores such as wiring up to EBuses so the entity hears about events. The matching disconnects belong in `DeActivate`.

**Q. What are best practices for adding or removing components at runtime?**
A. To add or strip a component at runtime, the owning entity has to be deactivated and then activated again. The operation is light on resources, but you have to keep state intact by stashing it before deactivation and putting it back after activation.

**Q. What are best practices for creating entities and adding components at runtime using C++?**
A. Runtime creation is supported by only a portion of Lumberyard's components. A custom component has to be written deliberately to allow runtime creation. For a discussion of the differences between editor and runtime components, see [Editor Components](component-entity-system-pg-editor-components.md).

## Creating System Components

### Creating System Components

Within Lumberyard's component entity framework, system components resemble ordinary components. The difference is that they govern how the engine itself behaves rather than how a game entity behaves. As first-class pieces of the game engine, they are folded in deeply and early during initialization. For more information, see [System Components](az-module-system-components.md) in the [AZ Modules](az-modules-intro.md) section.

A system component, like any Lumberyard [component](component-entity-system-create-component.md), can offer services and can depend on or require the services of other system components. The exact ordering of engine initialization and of system dependencies is something Lumberyard controls precisely.

As you write system components, hold to the usual component-authoring best practices. For instance, your system components ought to make use of the following:
+ [Working with the Event Bus (EBus) system](ebus-intro.md) to expose their interfaces.
+ [Reflection](component-entity-system-reflect-component.md) to serialize and edit settings in the [Advanced Settings dialog of the Project Configurator](az-module-system-entities-configuring.md).
+ The same [AZ::Component Functions](component-entity-system-create-component.md#component-entity-system-create-component-az-functions) for activation and deactivation.

**Important**
As with game components, system components commonly expose request and notification buses. But since they are global systems, they should not assign IDs to their buses the way game components do. Game developers ought to be able to call into your system's EBuses without ever touching or even being aware of the system entity that houses every system component.

**Topics**
+ [Creating a System Component in a Gem](#component-entity-system-pg-creating-system-components-gem)
+ [Making a Component a System Component](#component-entity-system-pg-creating-system-components-defining)

### Creating a System Component in a Gem

Through gems and AZ modules, Lumberyard lets you author your own system components. A gem is just a specialized form of an AZ module. For more information, see [Gems and AZ Modules](az-module-gems.md). The game code for most Lumberyard titles is arranged into one or more gems. Such gems may hold both system components that hook into the game engine and components meant for game entities.

As you build a system component inside a gem, keep these requirements in mind:
+ The system component has to be returned from your gem's `GetRequiredSystemComponents()` function.
+ Place your `GemNameBus.h` file in the `lumberyard_version\dev\Gems\GemName\Code\Include\GemName\` directory.
+ Place your component source files in the `lumberyard_version\dev\Gems\GemName\Code\Source\` directory.

### Example: HttpRequestorSystemComponent

Asynchronous HTTP/HTTPS requests are issued by the [HttpRequestor gem](http-requestor-gem.md), which hands the response data back through a callback you supply. Communication in the HttpRequestor gem runs over the EBus, and every request it makes is asynchronous. The `HttpRequestorSystemComponent` belongs to the HttpRequestor gem. The gem's source files live under the `lumberyard_version\dev\Gems\HttpRequestor\Code\` directory.

**The HttpRequestor EBus**

Below is the EBus implementation for HttpRequestor (`HttpRequestorBus.h`).

```
...
#include <AzCore/EBus/EBus.h>
#include "HttpTypes.h"

namespace HttpRequestor
{
    class HttpRequestorRequests
        : public AZ::EBusTraits
    {

public:
        static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Single;
        static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::Single;

// Public functions
        virtual void AddRequest(const AZStd::string& URI, Aws::Http::HttpMethod method, const Callback& callback) = 0;
        virtual void AddRequestWithHeaders(const AZStd::string& URI, Aws::Http::HttpMethod method, const Headers & headers, const Callback& callback) = 0;
        virtual void AddRequestWithHeadersAndBody(const AZStd::string& URI, Aws::Http::HttpMethod method, const Headers & headers, const AZStd::string& body, const Callback& callback) = 0;

virtual void AddTextRequest(const AZStd::string& URI, Aws::Http::HttpMethod method, const TextCallback& callback) = 0;
        virtual void AddTextRequestWithHeaders(const AZStd::string& URI, Aws::Http::HttpMethod method, const Headers & headers, const TextCallback& callback) = 0;
        virtual void AddTextRequestWithHeadersAndBody(const AZStd::string& URI, Aws::Http::HttpMethod method, const Headers & headers, const AZStd::string& body, const TextCallback& callback) = 0;
    };

using HttpRequestorRequestBus = AZ::EBus<HttpRequestorRequests>;
} // namespace HttpRequestor
```

**The HttpRequestorSystemComponent Class**

Below is the `HttpRequestorSystemComponent` class (`HttpRequestorSystemComponent.h`).

```
...
#include <AzCore/Component/Component.h>
#include <HttpRequestor/HttpRequestorBus.h>
#include "HttpRequestManager.h"

namespace HttpRequestor
{
    class HttpRequestorSystemComponent
        : public AZ::Component
        , protected HttpRequestorRequestBus::Handler
    {
    public:
        AZ_COMPONENT(HttpRequestorSystemComponent, "{CF29468F-1F67-497F-B4FF-C0F123584864}");

static void Reflect(AZ::ReflectContext* context);

static void GetProvidedServices(AZ::ComponentDescriptor::DependencyArrayType& provided);
        static void GetIncompatibleServices(AZ::ComponentDescriptor::DependencyArrayType& incompatible);
        static void GetRequiredServices(AZ::ComponentDescriptor::DependencyArrayType& required);
        static void GetDependentServices(AZ::ComponentDescriptor::DependencyArrayType& dependent);

protected:
        ////////////////////////////////////////////////////////////////////////
        // HttpRequestorRequestBus interface implementation
        ////////////////////////////////////////////////////////////////////////
        void AddRequest(const AZStd::string& URI, Aws::Http::HttpMethod method, const Callback& callback) override;
        void AddRequestWithHeaders(const AZStd::string& URI, Aws::Http::HttpMethod method, const Headers & headers, const Callback& callback) override;
        void AddRequestWithHeadersAndBody(const AZStd::string& URI, Aws::Http::HttpMethod method, const Headers & headers, const AZStd::string& body, const Callback& callback) override;

void AddTextRequest(const AZStd::string& URI, Aws::Http::HttpMethod method, const TextCallback& callback) override;
        void AddTextRequestWithHeaders(const AZStd::string& URI, Aws::Http::HttpMethod method, const Headers & headers, const TextCallback& callback) override;
        void AddTextRequestWithHeadersAndBody(const AZStd::string& URI, Aws::Http::HttpMethod method, const Headers & headers, const AZStd::string& body, const TextCallback& callback) override;

////////////////////////////////////////////////////////////////////////
        // AZ::Component interface implementation
        void Init() override;
        void Activate() override;
        void Deactivate() override;
        ////////////////////////////////////////////////////////////////////////

private:
        ManagerPtr              m_httpManager;
    };
}
```

### Making a Component a System Component

Once your component's code is written, register it with your project's system entity to turn it into a system component.

**To define a component as a system component**

1. During application startup, call the `GetRequiredSystemComponents()` function to attach your component to your project's system entity.

The example below comes from `HttpRequestorModule.cpp`.

```
   ...
   #include "HttpRequestor_precompiled.h"
   #include "HttpRequestorSystemComponent.h"
   #include <AzCore/Module/Module.h>

namespace HttpRequestor
   {
       class HttpRequestorModule
           : public AZ::Module
       {
       public:
           AZ_RTTI(HttpRequestorModule, "{FD411E40-AF83-4F6B-A5A3-F59AB71150BF}", AZ::Module);

HttpRequestorModule()
               : AZ::Module()
           {
               // Push results of [MyComponent]::CreateDescriptor() into m_descriptors here.
               m_descriptors.insert(m_descriptors.end(), {
                   HttpRequestorSystemComponent::CreateDescriptor(),
               });
           }

/**
            * Add required SystemComponents to the SystemEntity.
            */
           AZ::ComponentTypeList GetRequiredSystemComponents() const override
           {
               return AZ::ComponentTypeList{
                   azrtti_typeid<HttpRequestorSystemComponent>(),
               };
           }
       };
   }
   ...
   ```

1. (Optional) Surface the system component in the [System Entity Editor](configurator-advanced.md#configurator-advanced-system-entity-editor). This lets game developers tune the component's properties per project. To do it, reflect the system component into the `EditContext` and assign the `AppearsInAddComponentMenu` field a value of `System`.

The example below comes from `HttpRequestorSystemComponent.cpp`.

```
   ...
   #include "HttpRequestor_precompiled.h"

#include <AzCore/Serialization/SerializeContext.h>
   #include <AzCore/Serialization/EditContext.h>

#include "HttpRequestorSystemComponent.h"

namespace HttpRequestor
   {
   ...
       void HttpRequestorSystemComponent::Reflect(AZ::ReflectContext* context)
       {
           if (AZ::SerializeContext* serialize = azrtti_cast<AZ::SerializeContext*>(context))
           {
               serialize->Class<HttpRequestorSystemComponent>()
                   ->Version(1)
                   ;

if (AZ::EditContext* ec = serialize->GetEditContext())
               {
                   ec->Class<HttpRequestorSystemComponent>("HttpRequestor", "Will make HTTP Rest calls")
                       ->ClassElement(AZ::Edit::ClassElements::EditorData, "")
                           // ->Attribute(AZ::Edit::Attributes::Category, "") Set a category
                           ->Attribute(AZ::Edit::Attributes::AppearsInAddComponentMenu, AZ_CRC("System"))
                           ->Attribute(AZ::Edit::Attributes::AutoExpand, true)
                       ;
               }
           }
       }
   ...
   }
   ```

In that code, the `"HttpRequestor"` and `"Will make HTTP Rest calls"` strings set the component's UI name and tooltip text in the **Add Component** list. Which group the component lands in is set by the `Category` field. Here nothing is passed for it, so the component falls into the default **Miscellaneous** group.

Here is how that turns out in the System Entity Editor.
![[The HttpRequestor system component appears in the System Entity Editor Add Component menu]]

Walkthrough steps for adding a system component to a project from the System Entity Editor are covered in [Configuring System Entities](az-module-system-entities-configuring.md).

## Editor Components

### Editor Components

A number of Lumberyard components come split into separate `editor` and `runtime` versions. It is the editor version that runs inside the editor. The runtime version takes over for level playback, whether in game or within the editor once you hit **Ctrl+G** or click the **AI/Physics** button under the viewport. By splitting them this way, Lumberyard keeps tools-specific code and data apart from the slimmer runtime component data. As a rule, runtime game components have no need of editor counterparts. Components only rarely have to be fully live during editing. The light and mesh components break this rule, since they have to act the same at edit time as they do at run time.

Runtime components fully support `EditContext` reflection. Only at edit time are editor components active. When Lumberyard handles a level or dynamic slice at run time, it substitutes the runtime equivalents of editor components. Pulling from the `EditContext` of a runtime component is normally enough to deliver a rich editing experience.

**Important**
Editor components are optional. You only need an editor component when one of these holds true:
Your component has to be fully live at edit time. Here, edit time means ordinary editing mode; the runtime components handle **AI/Physics** mode and gameplay (**Ctrl+G**).
You have to fold in special tools functionality for your component that you compile into your editor binaries alone.
Your component does its job purely in the editor and ships no runtime component (for example, a component that drives selection logic).

### Sample Editor Component

A sample editor component is shown in the code below.

```
/* Include the following headers:
 * EditorComponentBase.h - the editor component base class. Derive from
 * this class to create a component to use in the editor that is the
 * counterpart of the version of the component that is used during runtime.
 * EntityDebugDisplayBus.h - provides a debug draw API to be used by components.
 * EditorVisibilityBus.h - controls whether an entity is shown or hidden in the editor
 * MyComponent.h - header file for the runtime version of the component.
*/
#include <AzToolsFramework/ToolsComponents/EditorComponentBase.h>
#include <AzToolsFramework/ToolsComponents/EditorVisibilityBus.h>
#include <AzFramework/Entity/EntityDebugDisplayBus.h>
#include <MyComponent.h>

class MyEditorComponent
      : public AzToolsFramework::Components::EditorComponentBase
      , private AzFramework::EntityDebugDisplayEventBus::Handler
{
public:
      AZ_EDITOR_COMPONENT(MyEditorComponent, "{5034A7F3-63DB-4298-83AA-915AB23EFEA0}");

// Perform reflection for this component. The context parameter is the reflection context.
      static void Reflect(AZ::ReflectContext* context);

// AZ::Component interface implementation.
      void Init() override;
      void Activate() override;
      void Deactivate() override;

// AzFramework::EntityDebugDisplayEventBus implementation.
      void DisplayEntityViewport(const AzFramework::ViewportInfo& viewportInfo, AzFramework::DebugDisplayRequests& debugDisplay) override;

// Optional functions for defining provided and dependent services.
      static void GetProvidedServices(AZ::ComponentDescriptor::DependencyArrayType& provided);
      static void GetDependentServices(AZ::ComponentDescriptor::DependencyArrayType& dependent);
      static void GetRequiredServices(AZ::ComponentDescriptor::DependencyArrayType& required);
      static void GetIncompatibleServices(AZ::ComponentDescriptor::DependencyArrayType& incompatible);

// Faciliate the translation of an editor component into a runtime component.
      void BuildGameEntity(AZ::Entity* gameEntity) override;

};
```

### Editor Component and Runtime Component Differences

An editor component's code closely mirrors a runtime component's code. The sections that follow call out where they diverge. Treat editor component code as identical to runtime component code apart from the differences noted. For more information, see [Creating a Component](component-entity-system-create-component.md).

### Base Classes

Somewhere up its inheritance chain, every editor component carries the `AzToolsFramework::Components::EditorComponentBase` class. A component that has to render edit-time visuals must act as a handler on the `AzFramework::EntityDebugDisplayEventBus::Handler` bus, as shown below.

```
#include <AzToolsFramework/ToolsComponents/EditorComponentBase.h>
#include <AzFramework/Entity/EntityDebugDisplayBus.h>
...
class MyComponent
      : public AzToolsFramework::Components::EditorComponentBase
      , private AzFramework::EntityDebugDisplayEventBus::Handler
```

### Macro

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
