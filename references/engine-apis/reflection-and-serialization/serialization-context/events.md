# Serialization Context: Events

<a id="source-events"></a>

Serialization event handlers let you run logic either ahead of or after reading or writing serialized data. As one use, responding to serialization events gives you a place to run data-specific runtime setup tied to whatever is being serialized.

You build a serialization event handler by implementing the `AZ::SerializeContext::IEventHandler` interface, demonstrated in the sample below.

In this case the handler refreshes a map container inside the `SceneData` class once a `SceneData` instance has finished serializing.

```
class SceneDataEventHandler : public AZ::SerializeContext::IEventHandler
{
public:
	/// Rebuild the endpoint map.
	void OnWriteEnd(void* classPtr) override
	{
		auto* sceneData = reinterpret_cast<SceneData*>(classPtr);
		BuildEndpointMap((*sceneData));
	}
}; 

// Next add the event handler to the reflection of the class that needs to perform additional data processing.

if (AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(context))
{
    serializeContext->Class<SceneData>()
          ->EventHandler<SceneDataEventHandler>()
          ;
}
```


Prerequisites: [owning section or bus context](fields.md).
