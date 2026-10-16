# Parts of an AZ Module, Explained: The Module Class

<a id="source-the-module-class"></a>

Each AZ module is required to contain a class inheriting from `AZ::Module`. Once an application loads the module, one instance of that class comes into being right at the start of the application's life, its virtual functions firing at the appropriate moments as the application moves along its [bootstrapping process](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-bootstrap.md). Whatever components the module declares get [reflected](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-reflect-component.md) by this class, which also hangs critical components onto the [system entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-system-entities-configuring.md).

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

We recommend keeping your `AZ::Module` class as light on implementation code as possible. By the time the `AZ::Module` class is created, the application is barely starting up and many systems aren't there yet. If the `AZ::Module` class goes ahead and creates a singleton or manager class, nothing guarantees that the systems it relies on are ready yet. A better approach: construct your singletons as Lumberyard [system components](../system-components/smart-initialization-order.md), since those get to set their own initialization order.

Since Lumberyard 1.5, AZ modules are what gems get built from. The "HelloWorld" AZ module below came out of [creating a new gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md). Here the `CryHooksModule` class acts as a convenience wrapper over `AZ::Module`, handing your entire module access to `gEnv`.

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


Prerequisites: [owning section or bus context](overview.md).
