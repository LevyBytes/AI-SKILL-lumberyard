# Lighting Arc: Request Bus Example Script, EBus Notification Bus Interface, OnSpark, Notification Bus Example Script

<a id="source-request-bus-example-script"></a> <a id="source-ebus-notification-bus-interface"></a> <a id="source-onspark"></a> <a id="source-notification-bus-example-script"></a>

```
function example:OnActivate()
    -- Send some events to a LightningArcComponent attached to the same entity as this script
    LightningArcComponentRequestBus.Event.Toggle(self.entityId)
    LightningArcComponentRequestBus.Event.SetDelayVariation(self.entityId, 0.4)
end
```

### EBus Notification Bus Interface

To talk to the other components in your game, use the notification functions below over the **Lightning Arc** component's notification EBus interface.

To read more about the Event Bus (EBus) interface, refer to [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

### OnSpark

Fires an event whenever the named component sparks.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### Notification Bus Example Script

```
function example:OnActivate()
    -- Listen for lightning arc notifications on the same entity to which this script is attached
    self.lightningArcHandler = LightningArcComponentNotificationBus.Connect(self, self.entityId)
end
 
function example:OnSpark()
    Debug.Log("On Spark Triggered")
end
 
function example:OnDeactivate()
    self.lightningArcHandler:Disconnect()
end
```

Prerequisites: [owning Lighting Arc context](lightning-arc-component-properties.md).
