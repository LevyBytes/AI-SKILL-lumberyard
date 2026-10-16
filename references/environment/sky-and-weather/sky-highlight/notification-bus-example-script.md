# Sky Highlight: Notification Bus Example Script

<a id="source-notification-bus-example-script"></a>

```
function example:OnActivate()
    SkyHighlightComponentRequestBus.Event.Toggle(self.entityId)
    SkyHighlightComponentRequestBus.Event.SetColorMultiplier(self.entityId, 10)
end
```

Prerequisites: [owning Sky Highlight context](component-properties.md).
