# Creating a Component: Creating a Component, Component Example

<a id="source-creating-a-component"></a> <a id="source-creating-a-component-1"></a> <a id="source-component-example"></a>

In Lumberyard, a component is just a plain class that derives from Lumberyard's `AZ::Component`. What a component does comes down to the data it reflects plus whatever it runs when it activates. This section covers writing Lumberyard components in code. For how to add and tailor the components already in Lumberyard Editor, see Working with component entities.

### Component Example

Here's a skeleton for an example component class:

```
#include <AzCore/Component/Component.h>

class MyComponent 
      : public AZ::Component
{
public:
      AZ_COMPONENT(MyComponent, "{0C09F774-DECA-40C4-8B54-3A93033EC381}", AZ::Component);
 
      // AZ::Component interface implementation.
      void Init() override            {}
      void Activate() override      {}
      void Deactivate() override      {}

      // Required Reflect function.
      static void Reflect(AZ::ReflectContext* context);
 
      // Optional functions for defining provided and dependent services.
      static void GetProvidedServices(AZ::ComponentDescriptor::DependencyArrayType& provided);
      static void GetDependentServices(AZ::ComponentDescriptor::DependencyArrayType& dependent);
      static void GetRequiredServices(AZ::ComponentDescriptor::DependencyArrayType& required);
      static void GetIncompatibleServices(AZ::ComponentDescriptor::DependencyArrayType& incompatible);
};
```
