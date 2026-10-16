# Creating System Components: Making a Component a System Component

<a id="source-making-a-component-a-system-component"></a>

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

1. (Optional) Surface the system component in the [System Entity Editor](../../projects/configuring-advanced-settings.md). This lets game developers tune the component's properties per project. To do it, reflect the system component into the `EditContext` and assign the `AppearsInAddComponentMenu` field a value of `System`.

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
Illustration: The HttpRequestor system component appears in the System Entity Editor Add Component menu ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-pg-creating-system-components.md)).

Walkthrough steps for adding a system component to a project from the System Entity Editor are covered in [Configuring System Entities](../../build-tools/configuring-system-entities/overview.md).


Prerequisites: [owning section or bus context](creating-a-system-component-in-a-gem.md).
