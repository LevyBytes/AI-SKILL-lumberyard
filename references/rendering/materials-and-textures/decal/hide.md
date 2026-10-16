# Decal: Hide

<a id="source-hide"></a>

Hides the decal.

**Parameters**
None

Below is a sample script that uses the **Request Bus Interface**.

```
function decalexample:OnActivate()
    DecalComponentRequestBus.Event.Hide(self.entityId)
    DecalComponentRequestBus.Event.Show(self.entityId)
    DecalComponentRequestBus.Event.SetVisibility(self.entityId, false)
end
```


Prerequisites: [owning Decal context](component-properties.md).
