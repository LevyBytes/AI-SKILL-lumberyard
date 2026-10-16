# System Components: Required System Components

<a id="source-required-system-components"></a>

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

Should a system component instead be optional, it can be tacked on through [Advanced Settings in the Project Configurator](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-system-entities-configuring.md).

Prerequisites: [owning section or bus context](smart-initialization-order.md).
