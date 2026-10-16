# Components and EBuses: Components as EBus Handlers

<a id="source-components-as-ebus-handlers"></a>

With the EBus event groups built and the EBuses defined, deriving from the EBus handler lets your component carry out the EBus interface. The sample below comes from the `TransformComponent`.

```
class TransformComponent
      : public AZ::Component
    , private AZ::TransformComponentRequestBus::Handler
{
      ...

      // TransformBus.
      
      /// Returns true if the tm was set to the local transform.
      const AZ::Transform& GetLocalTM() override { return m_localTM; }
      
      /// Sets the local transform and notifies all interested parties.
      void SetLocalTM(const AZ::Transform& tm) override;
      
      /// Returns true if the transform was set to the world transform.
      const AZ::Transform& GetWorldTM() override { return m_worldTM; }
      
      /// Sets the world transform and notifies all interested parties.
      void SetWorldTM(const AZ::Transform& tm) override;
      
      /// Returns both local and world transforms.
      void GetLocalAndWorld(AZ::Transform& localTM, AZ::Transform& worldTM) override { localTM = m_localTM; worldTM = m_worldTM; }

      ...
}
```

From here you can flesh out the declared methods inside the `TransformComponent`. Once the `TransformComponent` connects to the EBus for its entity ID, its event handlers fire whenever an event goes out on that bus or ID.


Prerequisites: [owning section or bus context](request-bus.md).
