# Geom Cache: GeometryCacheComponentNotifications Interface

<a id="source-geometrycachecomponentnotifications-interface"></a>

Reacting to events that occur within the **Geometry Cache** component goes through this EBus.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

**GeometryCacheComponentNotifications**

| Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| OnPlaybackStart | Fires the moment geometry cache playback begins. | None | None | Yes |
| OnPlaybackPause | Fires the moment geometry cache playback is suspended. | None | None | Yes |
| OnPlaybackStop | Fires the moment geometry cache playback halts. | None | None | Yes |
| OnStandinChanged | Fires whenever the geometry cache switches which stand-in is active. This **does** fire when a stand-in switches off and the Geometry Cache turns active in its place. The parameter carries which StandinType the Geometry Cache has switched to. | StandinType | None | Yes |

A sample notification bus script appears below.

```
function example:OnActivate()
    self.geometryCacheNotificationHandler = GeomCacheComponentNotificationBus.Connect(self, self.entityId);
end
 
function example:OnPlaybackStart()
    Debug.Log("Playback Started");
end
 
function example:OnDeactivate()
    self.geometryCacheNotificationHandler:Disconnect();
end
```


Prerequisites: [owning Geom Cache context](parameters.md).
