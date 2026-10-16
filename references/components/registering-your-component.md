# Registering Your Component: Registering Your Component

<a id="source-registering-your-component"></a> <a id="source-registering-your-component-1"></a>

Component registration happens during application startup. You carry it out inside the `AZ::Module class` of whichever module the component is written in.

In the sample module below, descriptors are created for the components declared inside that module.

```
//MyModule.cpp 

MyModule::MyModule()
{
    // Create descriptors for components declared within this module.
    m_descriptors.insert(m_descriptors.end(), {
        MyComponent::CreateDescriptor(),
    });
}
```

For more information, see the [The Module Class](../build-tools/parts-of-an-az-module-explained/the-module-class.md) section of the [Using AZ Modules to Initialize Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-modules-intro.md).
