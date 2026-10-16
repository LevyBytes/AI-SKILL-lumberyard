# Using GridMate for Large\-Scale Worlds: Interest Manager Component

<a id="source-interest-manager-component"></a>

Lumberyard's `AzFramework::InterestManagerComponent` is meant to serve as a system component within your application.

When it runs, the `InterestManagerComponent` brings up both the interest manager and these built-in rule handlers:
+ Proximity rule handler (`GridMate::ProximityInterestHandler`) – Reach for the proximity rule handler when you want each peer's visible entities decided by spatial proximity. Axis-aligned bounding boxes drive this handler.
+ Bitmask rule handler (`GridMate::BitmaskInterestHandler`) – Reach for the bitmask rule handler when you want replicas filtered out according to a bit mask value, which suits entities whose visibility comes down to custom grouping.

You register `InterestManagerComponent` as a system component by overriding `AZ:: Module:: GetRequiredSystemComponents()`. Being a system component, the `InterestManagerComponent` comes up ahead of any nonsystem entities and nonsystem components. For further detail, see [System Components](../../build-tools/system-components/smart-initialization-order.md).

The code below is provided for reference; its source file is `\dev\MultiplayerSample\Gem\Code\Source\MultiplayerSampleModule.cpp`.

```
class MultiplayerSample
    : public CryHooksModule
{
    public:
        MultiplayerSample()
            : CryHooksModule()
        {
            ...
            // System Components
            RegisterSystemComponent<AzFramework::InterestManagerComponent>(); // enabling interest management
			...
        } 
		template<class T>
        void RegisterSystemComponent()
        {
            m_descriptors.push_back(T::CreateDescriptor());
            m_systemComponents.push_back(azrtti_typeid<T>());
        } 
        /**
         * Add required SystemComponents to the SystemEntity.
         */
        AZ::ComponentTypeList GetRequiredSystemComponents() const
        {
            return m_systemComponents; // this is how Lumberyard will get your system components and attach them on your behalf
        }
		...
        AZ::ComponentTypeList m_systemComponents;
};
```


Prerequisites: [owning section or bus context](the-relationship-between-replica-manager-and-interest-manager.md).
