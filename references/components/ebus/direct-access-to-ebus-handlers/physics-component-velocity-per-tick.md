# Direct Access to EBus Handlers: Using PhysicsComponentRequestBus to Get the Velocity Every Tick

<a id="source-using-physicscomponentrequestbus-to-get-the-velocity-every-tick"></a>

This first example reads the velocity indirectly through the physics component EBus.

```
class PlayerAnimationController : public AZ::Component, private AZ::TickBus::Handler
{
public:
    // AZ::Component
    void Activate() override
    {
        AZ::TickBus::Handler::m_tickOrder = AZ::ComponentTickBus::TICK_PHYSICS + 1; // To be updated after the velocity is determined.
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
        // Get the velocity indirectly by using the physics component EBus.
        AZ::Vector3 velocity = AZ::Vector3::CreateZero();
        EBUS_EVENT_ID_RESULT(velocity, GetEntityId(), LmbrCentral::PhysicsComponentRequestBus, GetVelocity);

        // Do something with velocity here.
    }
};
```

This next example calls `FindFirstHandler()` to cache the handler, then reads the velocity by invoking the handler directly.

```
class PlayerAnimationController : public AZ::Component, private AZ::TickBus::Handler, private AZ::EntityBus::Handler
{
public:
    // AZ::Component
    void Activate() override
    {
        AZ::EntityBus::Handler::BusConnect(GetEntityId()); // For OnEntityActivated/OnEntityDeactivated.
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
        // Do this after all the other entity's components have been activated so that the
        // physics component has been already attached to the EBus.
        m_physicsComponentRequests = LmbrCentral::PhysicsComponentRequestBus::FindFirstHandler(GetEntityId());
        AZ::TickBus::Handler::m_tickOrder = AZ::ComponentTickBus::TICK_PHYSICS + 1; // To be updated after the velocity is determined.
        AZ::TickBus::Handler::BusConnect(); // For OnTick.
    }

    void OnEntityDeactivated(const AZ::EntityId &parentEntityId) override
    {
        AZ::TickBus::Handler::BusDisconnect();
        m_physicsComponentRequests = nullptr;
    }

    // AZ::TickBus::Handler
    void OnTick(float deltaTime, AZ::ScriptTimePoint time) override
    {
        // Get the velocity directly from the physics component handler.
        AZ::Vector3 velocity = m_physicsComponentRequests != nullptr ? m_physicsComponentRequests->GetVelocity() : AZ::Vector3::CreateZero();

        // Do something with velocity here.
    }

    LmbrCentral::PhysicsComponentRequests *m_physicsComponentRequests = nullptr;
};
```


Prerequisites: [owning Direct Access to EBus Handlers context](overview.md).
