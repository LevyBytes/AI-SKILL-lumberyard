# The Az Bootstrapping Process, Gems And Az Modules, Parts Of An Az Module Explained, System Components

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: The AZ Bootstrapping Process; Gems and AZ Modules; Parts of an AZ Module, Explained; System Components.

## The AZ Bootstrapping Process

### The AZ Bootstrapping Process

An AZ framework application brings its modules up from the dynamic libraries named in the [application descriptor file](az-module-system-entities-configuring.md#az-module-system-entities-configuring-app-descriptor-files), plus the static libraries referenced out of the `CreateStaticModules()` function.

As an `AzFramework::Application` starts, events unfold in this order:

1.  The executable starts.

1.  The `AzFramework::Application` class is initialized. It receives a path to an application descriptor file along with a pointer to a function that will build the `AZ::Modules` from static libraries.

1.  The application bootstraps only as far as it needs to in order to parse the application descriptor file.

1.  Out of that descriptor file come the memory allocator settings and the roster of dynamic libraries to load. Lumberyard, at this point, still can't pull the system entity from the file.

1.  Whatever systems were bootstrapped get torn down by Lumberyard, reconfigured against the settings it just read, and stood back up.

1.  Every dynamic library gets loaded.

1.  For each dynamic library, its `InitializeDynamicModule()` function fires, binding the DLL to the global `AZ::Environment`.

1.  Per static library, an `AZ::Module` instance gets constructed via the function pointer that came in back at step 2.

1.  Per dynamic library, the `CreateModuleClass()` function constructs its `AZ::Module` instance.

1.  For every AZ module, `RegisterComponentDescriptors()` runs. The application now grasps how to serialize whatever components a library defines.

1.  A second read of the descriptor file follows, this one extracting the system entity together with its components and their settings.

1.  For every AZ module, `GetRequiredSystemComponents()` runs. Whatever components the system entity lacks are added.

1.  The system entity is activated, and every one of its system components is activated in the proper order.

By this point initialization is complete and the game is running.

## Gems and AZ Modules

### Gems and AZ Modules

The gems system was built to make sharing code between projects easy. A gem is a reusable package of module code and assets that drops into or pulls out of a Lumberyard game with ease. Gems additionally encourage writing code more modularly than the legacy libraries did; each gem, for instance, keeps its public interface code files in its own include folder. Gems additionally bundle package-management metadata — semantic versioning among it — together with a means of declaring that one gem depends on another.

### Structure of a Gem

A gem's directory holds its contents laid out like this:

```
GemDirectory/
    Assets/
        (assets usable to projects)
    Code/
        Include/
            (public interface code files)
        Source/
            (private implementation code files)
        Tests/
            (code files for tests)
        wscript (waf build info)
    gem.json (gem metadata)
```

### Waf Integration

Every game project must spell out, explicitly, the gems it uses. When [Using the Waf Build System](waf-intro.md) runs, only the gems actually in use get built. Waf additionally opens a gem's `include/` directory up to whichever gems or projects have declared a dependency on it.

### Gems Built as AZ Modules

Every gem that ships with Lumberyard is built as an AZ module. Build a gem this way and the gem takes on the initialization functions the AZ framework expects. An AZ module gem exposes its public interfaces as [event buses](ebus-intro.md) and slots in more cleanly with the new [component entity system](component-intro.md).

Whenever you use the Project Configurator to turn a gem on or off, Lumberyard updates the [application descriptor file](az-module-system-entities-configuring.md#az-module-system-entities-configuring-app-descriptor-files) to suit, ensuring it references all AZ modules. Should you edit the `dev\<project_asset_directory>\gems.json` gem list by hand, the command below will refresh the application descriptor file:

```
dev\Tools\LmbrSetup\Win\lmbr.exe projects populate-appdescriptors
```

### About Gem Versioning

The `GemFormatVersion` value tracks how a gem is built. Gem version numbers along the lines of `0.1.0` instead point at the gem's API version.

Every gem from Lumberyard 1.4 and earlier (a legacy gem) carries a `GemFormatVersion` value of `2`. From Lumberyard 1.5 onward, all of Lumberyard's bundled gems are AZ modules and carry a `GemFormatVersion` value of `3`. That tells Lumberyard the gem is an AZ module and should be loaded as such.

A gem can additionally bear an API version number such as `0.1.0`, which stands apart from the `GemFormatVersion`. What the API version does is signal API changes to anyone using the gem; a bump in that number means consumers might have to update their code. Consider the Rain gem: its version holds at `0.1.0` right up until the API moves. Were you on the Rain gem shipped with Lumberyard 1.4, the Lumberyard 1.5 one drops in just as readily, no edits to your data or code required.

For more on gems, see [Add modular features and assets with Gems](gems-system-gems.md).

## Parts of an AZ Module, Explained

### Parts of an AZ Module, Explained

Three key pieces make up an AZ module: a class deriving from `AZ::Module`, a system component class, and one or more event buses that face outward.

What this page walks through is how a module initializes, how system components serve as singletons, the way EBus calls reach that singleton, and how you invoke the module externally after it's built.

### The Module Class

Each AZ module is required to contain a class inheriting from `AZ::Module`. Once an application loads the module, one instance of that class comes into being right at the start of the application's life, its virtual functions firing at the appropriate moments as the application moves along its [bootstrapping process](az-module-bootstrap.md). Whatever components the module declares get [reflected](component-entity-system-reflect-component.md) by this class, which also hangs critical components onto the [system entity](az-module-system-entities-configuring.md).

**Note**
At its foundation, each Lumberyard application owns exactly one system entity, brought into being the moment that application launches. The components riding on that entity — its system components — drive Lumberyard's major systems. That entity's ID never varies: it's `AZ::SystemEntityId (0)`.

Here's skeleton code laying out the bare bones of what an `AZ::Module` class looks like.

```
namespace AZ
{
    /**
     * AZ::Module enables static and dynamic modules (aka LIBs and DLLs) to
     * connect with the running \ref AZ::ComponentApplication.
     *
     * Each module should contain a class which inherits from AZ::Module.
     * This class must perform tasks such as reflecting the classes within
     * the module and adding critical components to the system entity.
     */
    class Module
    {
    public:
        Module();
        virtual ~Module();

/// Override to require specific components on the system entity.
        virtual ComponentTypeList GetRequiredSystemComponents() const;
    };
}
```

The `AZ::Module` class exposes each spot where it integrates with the AZ framework as a virtual function. Putting those integration spots on a class as virtual functions was deliberate: it keeps your setup logic looking as similar as it can, no matter whether that logic ships inside a static library or a dynamic one. The genuine difference shows up only in the very first setup calls, which must diverge for static versus dynamic libraries. Lumberyard hands you a macro to emit that tedious glue, so the engaging setup logic in your `AZ::Module` class is all you have to author.

We recommend keeping your `AZ::Module` class as light on implementation code as possible. By the time the `AZ::Module` class is created, the application is barely starting up and many systems aren't there yet. If the `AZ::Module` class goes ahead and creates a singleton or manager class, nothing guarantees that the systems it relies on are ready yet. A better approach: construct your singletons as Lumberyard [system components](az-module-system-components.md), since those get to set their own initialization order.

Since Lumberyard 1.5, AZ modules are what gems get built from. The "HelloWorld" AZ module below came out of [creating a new gem](gems-system-gems.md). Here the `CryHooksModule` class acts as a convenience wrapper over `AZ::Module`, handing your entire module access to `gEnv`.

```
// dev/Gems/HelloWorld/Code/Source/HelloWorldModule.cpp
#include "StdAfx.h"
#include <platform_impl.h>

#include "HelloWorldSystemComponent.h"

#include <IGem.h>

namespace HelloWorld
{
    class HelloWorldModule
        : public CryHooksModule
    {
    public:
        AZ_RTTI(HelloWorldModule, "{39C21561-D456-413F-8C83-4214F6DBC5A5}", CryHooksModule);

HelloWorldModule()
            : CryHooksModule()
        {
            // Create descriptors for components declared within this module.
            m_descriptors.insert(m_descriptors.end(), {
                HelloWorldSystemComponent::CreateDescriptor(),
            });
        }

// Add required system components to the system entity.
        AZ::ComponentTypeList GetRequiredSystemComponents() const override
        {
            return AZ::ComponentTypeList{
                azrtti_typeid<HelloWorldSystemComponent>(),
            };
        }
    };
}

// DO NOT MODIFY THIS LINE UNLESS YOU RENAME THE GEM
// The first parameter should be GemName_GemIdLower
// The second should be the fully qualified name of the class above
AZ_DECLARE_MODULE_CLASS(HelloWorld_010c14ae7f0f4eb1939405d439a9481a, HelloWorld::HelloWorldModule)
```

### The EBus

Your module's public [event buses](ebus-intro.md) (EBus) are how code on the outside both calls in and receives events back. Function calls between separate bodies of code are kept simple and safe by the EBus.

By default a new gem arrives with one EBus, as the example below shows.

```
// dev/Gems/HelloWorld/Code/Include/HelloWorld/HelloWorldBus.h
#pragma once
#include <AzCore/EBus/EBus.h>
namespace HelloWorld
{
    class HelloWorldRequests
        : public AZ::EBusTraits
    {
    public:
        //////////////////////////////////////////////////////////////////////////
        // EBusTraits overrides
        // These settings are for a "singleton" pattern.
        // A single handler can connect to the EBus.
        static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Single;
        // A single address exists on the EBus.
        static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::Single;
        //////////////////////////////////////////////////////////////////////////

// Put your public methods here
        virtual void SayHello(const char* name) = 0;
    };
    using HelloWorldRequestBus = AZ::EBus<HelloWorldRequests>;
} // namespace HelloWorld
```

Calls to this EBus get handled by the system component, as the next section describes.

### The System Component Class

Whenever a major system in your module calls for a singleton, build it as a system component. A fresh gem ships with one such system component out of the box. As the application starts up, the system component class gets instantiated and bound to the system entity (see `GetRequiredSystemComponents()` in `HelloWorldModule.cpp`).

For this particular example, calls arriving on the public EBus declared in `HelloWorldBus.h` are fielded by the system component class. The `HelloWorldSystemComponent` class is shown in the code below.

```
// dev/Gems/HelloWorld/Code/Source/HelloWorldSystemComponent.h
#pragma once
#include <AzCore/Component/Component.h>
#include <HelloWorld/HelloWorldBus.h>

namespace HelloWorld
{
    // The HelloWorldSystemComponent is placed on the system entity
    // and handles calls to the HelloWorldRequestBus.
    class HelloWorldSystemComponent
        : public AZ::Component
        , protected HelloWorldRequestBus::Handler
    {
    public:
        // Every component definition must contain the AZ_COMPONENT macro,
        // specifying the type name and a unique UUID.
        AZ_COMPONENT(HelloWorldSystemComponent, "{72DFB0EE-7422-4CEB-9A40-426F26530A92}");

static void Reflect(AZ::ReflectContext* context);

static void GetProvidedServices(AZ::ComponentDescriptor::DependencyArrayType& provided);
        static void GetIncompatibleServices(AZ::ComponentDescriptor::DependencyArrayType& incompatible);
        static void GetRequiredServices(AZ::ComponentDescriptor::DependencyArrayType& required);
        static void GetDependentServices(AZ::ComponentDescriptor::DependencyArrayType& dependent);

protected:
        ////////////////////////////////////////////////////////////////////////
        // AZ::Component interface implementation
        void Init() override;
        void Activate() override;
        void Deactivate() override;
        ////////////////////////////////////////////////////////////////////////

////////////////////////////////////////////////////////////////////////
        // HelloWorldRequestBus interface implementation
        void SayHello(const char* name) override;
        ////////////////////////////////////////////////////////////////////////
    };
}
// dev/Gems/HelloWorld/Code/Source/HelloWorldSystemComponent.cpp
#include "StdAfx.h"
#include <AzCore/Serialization/SerializeContext.h>
#include <AzCore/Serialization/EditContext.h>
#include "HelloWorldSystemComponent.h"

namespace HelloWorld
{
    void HelloWorldSystemComponent::Reflect(AZ::ReflectContext* context)
    {
        // Reflect properties that game developers may want to customize.
        if (AZ::SerializeContext* serialize = azrtti_cast<AZ::SerializeContext*>(context))
        {
            serialize->Class<HelloWorldSystemComponent, AZ::Component>()
                ->Version(0)
                ->SerializerForEmptyClass();

if (AZ::EditContext* ec = serialize->GetEditContext())
            {
                ec->Class<HelloWorldSystemComponent>("HelloWorld", "Says hello")
                    ->ClassElement(AZ::Edit::ClassElements::EditorData, "")
                        ->Attribute(AZ::Edit::Attributes::AppearsInAddComponentMenu, AZ_CRC("System"))
                        ->Attribute(AZ::Edit::Attributes::AutoExpand, true)
                    ;
            }
        }
    }

void HelloWorldSystemComponent::GetProvidedServices(AZ::ComponentDescriptor::DependencyArrayType& provided)
    {
        provided.push_back(AZ_CRC("HelloWorldService"));
    }

void HelloWorldSystemComponent::GetIncompatibleServices(AZ::ComponentDescriptor::DependencyArrayType& incompatible)
    {
        // Enforce singleton behavior by forbidding further components
        // which provide this same service from being added to an entity.
        incompatible.push_back(AZ_CRC("HelloWorldService"));
    }

void HelloWorldSystemComponent::GetRequiredServices(AZ::ComponentDescriptor::DependencyArrayType& required)
    {
        // This component does not depend upon any other services.
        (void)required;
    }

void HelloWorldSystemComponent::GetDependentServices(AZ::ComponentDescriptor::DependencyArrayType& dependent)
    {
        // This component does not depend upon any other services.
        (void)dependent;
    }

void HelloWorldSystemComponent::Init()
    {
    }

void HelloWorldSystemComponent::Activate()
    {
        // Activate() is where the component "turns on".
        // Begin handling calls to HelloWorldRequestBus
        HelloWorldRequestBus::Handler::BusConnect();
    }

void HelloWorldSystemComponent::Deactivate()
    {
        // Deactivate() is where the component "turns off".
        // Stop handling calls to HelloWorldRequestBus
        HelloWorldRequestBus::Handler::BusDisconnect();
    }

void HelloWorldSystemComponent::SayHello(const char* name)
    {
        AZ_Printf("HelloWorld", "Hello %s, you certainly look smashing tonight.", name);
    }
}
```

For more on system components, see [System Components](az-module-system-components.md).

## Calling the Module from External Code

Reaching into your module is a matter of calling your public function over EBus. The `SayHello` function is what this example runs with.

```
#include <HelloWorld/HelloWorldBus.h>

void InSomeFunctionSomewhere()
{
    // ...
	// Invoke the call through EBus.
    EBUS_EVENT(HelloWorld::HelloWorldRequestBus, SayHello, "Bruce");
    // ...
}
```

## System Components

### System Components

A conventional game engine teems with singleton classes, each one in charge of a major system. Lumberyard instead builds those singletons atop the very [component entity system](component-intro.md) that drives gameplay entities. When an application launches, a *system entity* gets created, and whatever components hang off it are termed *system components*. That entity's ID is forever `AZ::SystemEntityId (0)`.

Building your singletons as Lumberyard system components puts a powerful suite of complementary technologies at your fingertips, letting you solve problems along established patterns. This topic covers system components in detail.

### Smart Initialization Order

The bigger a game engine gets, the more singleton classes it tends to spawn. Often one such singleton has to talk to others to do its job. That makes the sequence in which singletons initialize enormously important. Lumberyard's answer is to build the singletons as components.

A component can declare the services it provides and the services it depends on. As components activate, they're sorted by these declared dependencies, which ensures proper initialization order.

In the example below are two components whose initialization sequence Lumberyard has worked out.

```
class AssetDatabaseComponent : public Component
{
    ...

static void GetProvidedServices(ComponentDescriptor::DependencyArrayType& provided)
    {
        provided.push_back(AZ_CRC("AssetDatabaseService"));
    }

...
};

class AssetCatalogComponent : public AZ::Component
{
    ...
    static void GetRequiredServices(AZ::ComponentDescriptor::DependencyArrayType& required)
    {
        required.push_back(AZ_CRC("AssetDatabaseService"));
    }
    ...
};
```

Here's what the example reveals:
+ `AssetDatabaseComponent` is activated ahead of `AssetCatalogComponent`.
+ Within the `AssetDatabaseComponent` class, the `GetProvidedServices` function shows the class offers a service called `AssetDatabaseService`.
+ Within the `AssetCatalogComponent` class, the `GetRequiredServices` function shows `AssetCatalogComponent` leans on `AssetDatabaseService`. Lumberyard picks up on that dependency and orders the initialization to match.

For more on the initialization order of components, see [The AZ Bootstrapping Process](az-module-bootstrap.md).

### Easily Configurable Components

Frequently a singleton carries settings worth tuning game by game. Trouble is, a low-level singleton may struggle to get at configuration data while the system that processes that data is still down. For that reason such low-level singletons tend to lean on bare-bones sources — command line parsers or `.ini` files, say.

A system component, by contrast, can expose its configuration via [AZ reflection](component-entity-system-reflect-component.md). Tapping that capability, the [Advanced Settings dialog box in the Project Configurator](az-module-system-entities-configuring.md) lets you set up each system component on a game-by-game basis. The Project Configurator emits an [application descriptor file](az-module-system-entities-configuring.md#az-module-system-entities-configuring-app-descriptor-files) carrying every system component's settings; that file then bootstraps the application and readies each component ahead of activation. It's the identical machinery the **[Entity Inspector](component-entity-inspector.md)** uses to configure gameplay entities inside Lumberyard Editor.

For more, see [Configuring System Entities](az-module-system-entities-configuring.md).

### Writing System Components

Flagging a component as a system component instead of a gameplay one comes down to one thing: while reflecting to the `EditContext`, give the `AppearsInAddComponentMenu` field a value of `System`.

In the example code below, `MemoryComponent` gets tagged as a system component.

```
void MemoryComponent::Reflect(ReflectContext* context)
{
    if (SerializeContext* serializeContext = azrtti_cast<SerializeContext*>(context))
    {
        ...
        if (EditContext* editContext = serializeContext->GetEditContext())
        {
            editContext->Class<MemoryComponent>("Memory System", "Manages memory allocators")
                ->ClassElement(AZ::Edit::ClassElements::EditorData, "")
                    ->Attribute(AZ::Edit::Attributes::AppearsInAddComponentMenu, AZ_CRC("System"))
                ...
        }
    }
}
```

For more on writing system components, see [Creating System Components](component-entity-system-pg-creating-system-components.md).

### Required System Components

Often enough, a module needs a certain system component to be present. That requirement gets stated via the module's `GetRequiredSystemComponents()` function, and whatever component type you name there is assured of existing once the application starts.

In the example below, the Oculus gem requires the `OculusDevice` component.

```
AZ::ComponentTypeList OculusGem::GetRequiredSystemComponents() const override
{
    return AZ::ComponentTypeList{
        azrtti_typeid<OculusDevice>(),
    };
}
```

Should a system component instead be optional, it can be tacked on through [Advanced Settings in the Project Configurator](az-module-system-entities-configuring.md).
