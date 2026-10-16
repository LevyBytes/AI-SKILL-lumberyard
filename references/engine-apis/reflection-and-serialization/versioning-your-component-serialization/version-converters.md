# Versioning your Component Serialization: Version Converters, Upgrade Class Builders

<a id="source-version-converters"></a> <a id="source-upgrade-class-builders"></a>

Whenever a version shifts, the resulting incompatibilities can mean data has to move from one format into another. The fix is to write a version converter that reshapes data "on the spot" so compatibility holds. You might reach for one, say, when you swap a data type or a container (for instance, an `AZStd::vector` turns into an `AZStd::unordered_map`).

Designate a version converter by way of the `Version` function described in the prior section, as the sample below shows.

```
serializeContext->Class<EditorEntitySortComponent, EditorComponentBase>()
    ->Version(2, &SerializationConverter)
```

The serialized data itself is what version converters act on directly.

To make writing version converters easier, Lumberyard ships helper functions plus examples like the ones below:
+ The `AZ::Utils::FindDescendantElements` helper function is what you use to track down a particular element to work on.
+ Reaching and reshaping serialized data is handled through the public functions of the `DataElementNode` class (`\dev\Code\Framework\AzCore\AzCore\Serialization\SerializeContext.h`).
+ For samples of version converters, look at the AZ core serialization unit test inside the `dev\Code\Framework\AzCore\Tests\Serialization.cpp` file.

Swapping out a container during a version conversion tends to follow this familiar sequence:

1. Check the version number of the data being serialized against the current one. When they differ, carry out the steps below.

1. Track down the element to convert using its `Crc32` key.

1. Make a container that will hold the converted elements.

1. Fill that new container from the data that already exists.

1. Drop the old element out of the root data.

1. Reuse that same `Crc32` key to attach the new container into the root data as a fresh element.

When that sequence finishes, the data is in its new format. The next time it serializes, it gets written out in the most recent format.

A sample of converting data appears below:

```
if (rootElement.GetVersion() <= 1)
{
	// This line of code:
	//  using Events = AZStd::vector<EBusEventEntry>;
	//  is changed to this:
	//  using EventMap = AZStd::unordered_map<AZ::Crc32, EBusEventEntry>; 
	auto ebusEventEntryElements = AZ::Utils::FindDescendantElements(serializeContext, rootElement, AZStd::vector<AZ::Crc32>{AZ_CRC("m_events", 0x191405b4), AZ_CRC("element", 0x41405e39)}); 
	EBusEventHandler::EventMap eventMap;
	for (AZ::SerializeContext::DataElementNode* ebusEventEntryElement : ebusEventEntryElements)
	{
		EBusEventEntry eventEntry;
		if (!ebusEventEntryElement->GetDataHierarchy(serializeContext, eventEntry))
		{
			return false;
		}
		AZ::Crc32 key = AZ::Crc32(eventEntry.m_eventName.c_str());
		AZ_Assert(eventMap.find(key) == eventMap.end(), "Duplicated event found while converting EBusEventHandler from version 1 to 2.");
		eventMap[key] = eventEntry;
	} 
    // Remove the previous Events element.
	rootElement.RemoveElementByName(AZ_CRC("m_events", 0x191405b4)); 
    // Replace it with the new EventMap element.
	if (rootElement.AddElementWithData(serializeContext, "m_eventMap", eventMap) == -1)
	{
		return false;
	} 
	return true;
}
```

**Note**
When a conversion fails and you need to raise a warning or an error (for asset builds, as an example), reach for the `AZ_Warning` or `AZ_Error` macro. The matching source code lives at `lumberyard_version\dev\Code\Framework\AzCore\AzCore\Debug\Trace.h`.

### Upgrade Class Builders

Versioning your component data structures gets tricky in the face of slice data patches. Version converters cannot upgrade data patches, since those patches lack the full picture of a component class. If you change a component's serialization without also upgrading data patches that hold partial component data, you risk crashes, corrupted slice data, or invalid slice files that won't load or edit and have to be rebuilt from the ground up.

Usually the answer is to pair NameChange and TypeChange class builders with your version converters. Doing so makes the serializer revise the data patch and carry out basic type changes along with field name changes. You can chain these builders to upgrade through several version changes at once, and you can also write them to bypass versions altogether.


Prerequisites: [owning section or bus context](overview.md).
