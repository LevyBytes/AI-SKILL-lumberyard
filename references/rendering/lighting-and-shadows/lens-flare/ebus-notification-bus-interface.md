# Lens Flare: EBus Notification Bus Interface

<a id="source-ebus-notification-bus-interface"></a>

To talk to the other components in your game, use the notification functions below over the EBus interface.

To read more about the Event Bus (EBus) interface, refer to [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).
+ **LensFlareTurnedOn** – Emits a signal once the lens flare turns on.
+ **LensFlareTurnedOff** – Emits a signal once the lens flare turns off.

What follows is a sample script that uses the **Request Bus Interface**.

```
function example:OnActivate()
    LensFlareComponentRequestBus.Event.SetLensFlareState(self.entityId, LensFlareComponentState.Off)
    LensFlareComponentRequestBus.Event.TurnOnLensFlare(self.entityId)
    LensFlareComponentRequestBus.Event.TurnOffLensFlare(self.entityId)
    LensFlareComponentRequestBus.Event.ToggleLensFlare(self.entityId)
end
```

Prerequisites: [owning Lens Flare context](component-properties.md).
