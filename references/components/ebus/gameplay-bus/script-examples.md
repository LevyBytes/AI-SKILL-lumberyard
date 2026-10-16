# Gameplay Bus: Script Examples

<a id="source-script-examples"></a>

The Lua snippets here demonstrate driving `GameplayNotificationBus` to govern what happens as an entity steps into and back out of lava.

1. The snippet below writes the `OnActivate` function for when the entity enters lava.

```
local InLavaBehavior ={
    Properties =
    {
    },
}

function InLavaBehavior:OnActivate()
    local gameplayId = GameplayNotificationId(self.entityId, "InLava")
    self.gameplayBus = GameplayNotificationBus.CreateHandler(self, inputBusId)
end
```

2. The snippet below writes the `OnEventBegin` function to kick off an animation tied to the event.

```
function InLavaBehavior:OnEventBegin(floatValue)
    local animInfo = AnimatedLayer("LavaHotFootDance", 0, true, 1.0, 0.0);
    SimpleAnimationComponentRequestBus.Event.StartAnimation(self.entityId, animInfo)

    -- tell the HUD to transition the screen effect to "In Lava"
    local gameplayId = GameplayNotificationId(EntityId(), "TransitionScreenEffect")
    GameplayNotificationBus.Event.OnEventBegin(gameplayId, "In Lava")
end
```

3. The snippet below writes the `OnEventUpdating` function to keep a health component posted on the entity's state.

```
function InLavaBehavior:OnEventUpdating(floatValue)
    -- alert the health component (this gameplay component is an example only) that we are taking damage, it can handle any death transitions
    HealthComponentBus.Event.TakeDamage(self.entityId, floatValue)
end
```

4. The snippet below writes the `OnEventEnd` function to stop the animation and put things back to normal.

```
function InLavaBehavior:OnEventEnd(floatValue)
    local animInfo = AnimatedLayer("Idle", 0, true, 1.0, 0.0);
    SimpleAnimationComponentRequestBus.Event.StartAnimation(self.entityId, animInfo)

    -- tell the HUD to transition the screen effect to "Normal"
    local gameplayId = GameplayNotificationId(EntityId(), "TransitionScreenEffect")
    GameplayNotificationBus.Event.OnEventBegin(gameplayId, "Normal")
end
```

5. The snippet below writes the `OnDeactivate` function to drop off the gameplay bus.

```
function InLavaBehavior:OnDeactivate()
    self.gameplayBus:Disconnect()
end
 
return InLavaBehavior
```


Prerequisites: [owning Gameplay Bus context](gameplay-notification-id.md).
