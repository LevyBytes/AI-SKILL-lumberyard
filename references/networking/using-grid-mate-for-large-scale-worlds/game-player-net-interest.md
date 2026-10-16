# Using GridMate for Large\-Scale Worlds: Game Player Net Interest, Proximity Net Interest Component

<a id="source-game-player-net-interest"></a> <a id="source-proximity-net-interest-component"></a>

Spelling out which entities the game player cares about is the role of the game player net interest rule (`MultiplayerSample::GamePlayerNetInterest`), and it holds the `GridMate::ProximityInterestRule`. How wide the player's interest reaches is governed by the `mps_interestRadius` console variable. To make the player entity, the Multiplayer sample follows the procedure below; its source lives in `dev\MultiplayerSample\Gem\Code\Source\Components\Spawn\PlayerSpawnComponent.cpp`.

```
void PlayerSpawnComponent::SpawnPlayerEntity()
{
    if (m_playerEntity == nullptr)
    {
        m_playerEntity = aznew AZ::Entity("Game Player");
        if (m_playerEntity)
        {
            m_playerEntity->CreateComponent<GamePlayerComponent>();
            m_playerEntity->CreateComponent<GamePlayerNetInterest>();
            m_playerEntity->CreateComponent<AzFramework::NetBindingComponent>();
            m_playerEntity->Init();
            m_playerEntity->Activate(); 
            AZ::EntityBus::MultiHandler::BusConnect(m_playerEntity->GetId());
        } 
       ...
    }
}
```

`GamePlayerNetInterest::BindTargetEntity()` is where the rule gets built, and it fires once this entity's replica is bound. You'll find the source at `\dev\MultiplayerSample\Gem\Code\Source\Components\Networking\GamePlayerNetInterest.cpp`.

```
void GamePlayerNetInterest::BindTargetEntity(const AZ::EntityId& entityId)
{
	...
    PeerId peerId = InvalidReplicaPeerId;
    EBUS_EVENT_ID_RESULT(peerId, GetEntityId(), GamePlayerInterfaceBus, GetPeerId); // Find our own peer ID. 
    ProximityInterestHandler* proximityInterest = nullptr;
    EBUS_EVENT_RESULT(proximityInterest, AzFramework::InterestManagerRequestsBus, GetProximityInterest);
    if (proximityInterest)
    {
        m_proximityRule = proximityInterest->CreateRule(peerId); // Finally, create the interest manager rule.
    }
     ...
}
```

Once the rule exists, you can assign the spatial information whenever you like. The Multiplayer sample leans on `OnTick` to keep the player's position current. There, `GamePlayerNetInterest` reads the latest transform of the player's location and updates the local proximity rule to match. That source sits in `GamePlayerNetInterest.cpp`.

```
void GamePlayerNetInterest::OnTick(float deltaTime, AZ::ScriptTimePoint time)
{
    ...
    AZ::Transform worldTM;
    EBUS_EVENT_ID_RESULT(worldTM, m_targetEntityId, AZ::TransformBus, GetWorldTM); 
    // This updates your local proximity rules that define which entities you are interested in.
    m_proximityRule->Set(AZ::Aabb::CreateCenterRadius(worldTM.GetPosition(), m_interestRadius));
}
```

### Proximity Net Interest Component

For whatever entity it's attached to, the Proximity Net Interest component spells out that entity's attribute. It watches the entity's transform for changes and revises its internal attribute to suit, which lets the interest manager govern that entity's presence on peers according to each peer's game player net interest. Inside the **Entity Inspector**, this component shows up under the name **Proximity Interest attribute**.

Any entity subject to interest-manager filtering has the Proximity Net Interest component attached. It tracks transform changes coming from `TransformComponent` and updates its GridMate attribute to match. Below is the relevant snippet from `\dev\MultiplayerSample\Gem\Code\Source\Components\Networking\ProximityNetInterest.cpp`.

```
void ProximityNetInterestComponent::OnTransformChanged(const AZ::Transform& localTM, const AZ::Transform& worldTM)
{
    ...
    AZ::Aabb bbox = AZ::Aabb::CreateNull();
    CollisionInfo info;
    EBUS_EVENT_ID_RESULT(info, GetEntityId(), CollidableBus, GetCollisionInfo); // Get our bounding box.
    if (info.m_shape)
    {
        bbox = info.m_shape->GetEncompassingAabb();
    }
    m_attribute->Set(bbox); // Update GridMate::ProximityInterestAttribute value for the interest manager.
    ...
}
```


Prerequisites: [owning section or bus context](the-relationship-between-replica-manager-and-interest-manager.md).
