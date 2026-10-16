# Direct Access to EBus Handlers: Using TransformBus to Get the WorldTransform's Forward Vector Every Tick

<a id="source-using-transformbus-to-get-the-worldtransforms-forward-vector-every-tick"></a>

In this example the world transform's forward vector is obtained indirectly through the transform EBus.

```
class PlayerAnimationController : public AZ::Component, private AZ::TickBus::Handler
{
public:
    // AZ::Component
    void Activate() override
    {
        AZ::TickBus::Handler::m_tickOrder = AZ::ComponentTickBus::TICK_PHYSICS + 1; // // To be updated after the velocity is determined.
        AZ::TickBus::Handler::BusConnect(); // for OnTick
    }

    void Deactivate() override
    {
        AZ::TickBus::Handler::BusDisconnect();
    }
private:
    // AZ::TickBus::Handler
    void OnTick(float deltaTime, AZ::ScriptTimePoint time) override
    {
        // Get the forward vector indirectly by using the transform EBus.
        AZ::Transform worldTransform = AZ::Transform::CreateIdentity();
        EBUS_EVENT_ID_RESULT(worldTransform, GetEntityId(), AZ::TransformBus, GetWorldTM);
        AZ::Vector3 forward = worldTransform.GetBasisY();

        // Do something with "forward" here.
    }
};
```

This final example caches the handler and invokes it directly. Since every entity owns a transform, the entity already exposes an API operation for reaching the transform, so neither the EBus nor the `FindFirstHandler` function is needed.

```
class PlayerAnimationController : public AZ::Component, private AZ::TickBus::Handler, private AZ::EntityBus::Handler
{
public:
    // AZ::Component
    void Activate() override
    {
        AZ::EntityBus::Handler::BusConnect(GetEntityId()); // for OnEntityActivated/OnEntityDeactivated
    }

    void Deactivate() override
    {
        AZ::TickBus::Handler::BusDisconnect();
        AZ::EntityBus::Handler::BusDisconnect();
    }
private:
    // AZ::EntityBus::Handler
    void OnEntityActivated(const AZ::EntityId &parentEntityId) override
    {
        m_worldTransform = &GetEntity()->GetTransform()->GetWorldTM();
        AZ::TickBus::Handler::m_tickOrder = AZ::ComponentTickBus::TICK_PHYSICS + 1; // To be updated after the velocity is determined.
        AZ::TickBus::Handler::BusConnect(); // for OnTick
    }

    void OnEntityDeactivated(const AZ::EntityId &parentEntityId) override
    {
        AZ::TickBus::Handler::BusDisconnect();
        m_worldTransform = nullptr;
    }

    // AZ::TickBus::Handler
    void OnTick(float deltaTime, AZ::ScriptTimePoint time) override
    {
        // Get the forward vector directly from the AZ::Transform.
        AZ::Vector3 forward = m_worldTransform ? m_worldTransform->GetBasisY() : AZ::Vector3::CreateZero();

        // Do something with "forward" here.
    }

    const AZ::Transform *m_worldTransform = nullptr;
};
```

Prerequisites: [owning Direct Access to EBus Handlers context](overview.md).
