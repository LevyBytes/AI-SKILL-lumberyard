# Serialization Context

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

### Serialization Context

The serialization context (`\dev\Code\Framework\AzCore\AzCore\Serialization\SerializeContext.*`) is what gives persistence to C++ objects or to any Lumberyard type. To make it work, declare an `AzTypeInfo` or use `AZ_RTTI` (runtime type information), as the example below shows:

```
class SerializedObject
{
public:
    AZ_RTTI(SerializedObject, "");
    static void Reflect(AZ::ReflectContext* context)
    {
        SerializeContext* serializeContext = azrtti_cast<SerializeContext*>(reflection);
        if (serializeContext)
        {
            serializeContext->Class<SerializedObject>()
                ;
        }
    }
};
```

Native types and [POD structs] can be reflected for serialization too, by writing an `AZ_TYPE_INFO` specialization, as in the code example below:

```
AZ_TYPE_INFO_SPECIALIZE(AZStd::chrono::system_clock::time_point, "{5C48FD59-7267-405D-9C06-1EA31379FE82}");
AZ_TYPE_INFO_SPECIALIZE(float, "{EA2C3E90-AFBE-44d4-A90D-FAAF79BAF93D}");
```

### Fields

To tie a text string to the address of a serialized object's field, reach for the `Field` function, as in the example below. The builder pattern lets you serialize several fields in a row.

```
serializedContext->Class<SerializedObject>()
    ->Field("myIntField", &SerializedObject::myIntField)
    ->Field("myFloatField", &SerializedObject::myFloatField)
;
```

### Serializers

When you need custom data formats, serializers are a handy route. Should you want to run custom processing on an object before it is written or read, you can override Lumberyard's default serializer.

Overriding the default serializer means implementing the `AZ::SerializeContext::IDataSerializer` interface. The interface lets you control how data is handled as it streams into its persistent format. You can also use it to decide what happens when the reflected object is serialized (read or written).

A solid example of a custom serializer is the `AZ::Uuid` class `(\dev\Code\Framework\AzCore\AzCore\Math\MathReflection.cpp`). To save a UUID value, the code writes it straight into the stream. That part of the code is uncomplicated.

```
/// Store the class data into a binary buffer
size_t Uuid::Save(const void* classPtr, IO::GenericStream& stream, bool)
{
	const Uuid* uuidPtr = reinterpret_cast<const Uuid*>(classPtr);
	return static_cast<size_t>(stream.Write(16, reinterpret_cast<const void*>(uuidPtr->data)));
}
```

Loading a UUID is just as simple, except the code does a bit of error checking to confirm the data loaded the way it expected:

```
/// Load the class data from a stream.
bool Uuid::Load(void* classPtr, IO::GenericStream& stream, unsigned int /*version*/, bool)
{
	if (stream.GetLength() < 16)
	{
		return false;
	}
	Uuid* uuidPtr = reinterpret_cast<Uuid*>(classPtr);
	if (stream.Read(16, reinterpret_cast<void*>(&uuidPtr->data)) == 16)
	{
		return true;
	}
	return false;
}
```

The custom serializer carries functions that move the data back and forth between binary and text formats. Converting the data to text format lets you keep it in `.xml` or `.json` files.

The `DataToText` function below pulls the UUID's binary value off the incoming stream. It then turns that binary value into an `AZStd::string` and writes the result to the outgoing stream.

```
size_t Uuid::DataToText(IO::GenericStream& in, IO::GenericStream& out, bool)
{
	if (in.GetLength() < 16)
	{
		return 0;
	}
	Uuid value;
	void* dataPtr = reinterpret_cast<void*>(&value.data);
	in.Read(16, dataPtr);
	char str[128];
	value.ToString(str, 128);
	AZStd::string outText = str;
	return static_cast<size_t>(out.Write(outText.size(), outText.data()));
}
```

The `TextToData` function below takes the text input string, turns it into binary UUID format, and then writes that binary data out to the stream.

```
/// Convert text data to binary to support the loading of legacy formats.
// Respect the text version if the text->binary format has changed!
size_t Uuid::TextToData(const char* text, unsigned int, IO::GenericStream& stream, bool)
{
	Uuid uuid = Uuid::CreateString(text);
	stream.Seek(0, IO::GenericStream::ST_SEEK_BEGIN);
	return static_cast<size_t>(stream.Write(16, uuid.data));
}
```

### Data Containers

Data containers are your tool for building custom serialization for templates and for types not reflected directly through the `SerializeContext::Reflect` function.

Making a data container means implementing the `AZ::SerializeContext::IDataContainer` interface. With this interface you can supply serialization for a class or a template of classes and let the user pick which elements get serialized. That is feasible because `IDataContainer` lets the user override an `EnumElements` function. The `EnumElements` function settles which elements of the serialized class are enumerated and therefore eligible for serialization.

### Templates

For adding template support to the serialization context, data containers are the best route. The templates below carry a [metaclass] that implements the `IDataContainer` interface and serializes the templates.

```
AZStd::vector<T>
AZStd::basic_string<T>
AZStd::unique_ptr<T>
```

### Nontemplate Types

The `IDataContainer` interface also serves to serialize nontemplate types such as `AZStd::any`. That is because the kind of element being serialized depends on whatever type the `AZStd::any` object happens to hold.

**Stable Elements**
Elements count as stable when their pointers stay put as other elements join or leave a container. Lumberyard's take on stable elements lines up with the [C++17] rules for iterator invalidation, documented in section 26 of the [ISO/IEC 14882:2017(E)] standard. The elements in types such as `AZStd::vector` are not stable, since they sit in a contiguous sequence. Remove an element that is not at the vector's end, and every element after it in memory has to shift left to keep the sequence contiguous. Stable elements, by contrast, can be pulled from a container without disturbing the rest of its elements. The `IsStableElements` function tells you the state of a container's elements. Where a container's elements are not stable, you have to enumerate them so they can be serialized.

The code example below shows how to wire up serialization for a container that holds a dynamic sequence of homogenous elements.

```
template<class T, bool IsStableIterators>
class AZStdBasicContainer
    : public SerializeContext::IDataContainer
{
public:
    typedef typename T::value_type ValueType;
    typedef typename AZStd::remove_pointer<typename T::value_type>::type ValueClass;
    ///... Functions implementing the IDataContainer interface
};
```

A `SerializeContext::ClassElement` is a struct that pins down one serialized element of a class uniquely. Among its fields are the following:
+ `TypeId` – an ID for looking up data in `ClassData` within the `SerializeContext.`
+ `Name`, `NameCrc` – The serialized element's name plus its matching CRC.
+ Serialization attributes that are specific to the element

To find the name of the `SerializeContext::ClassElement` the data container backs, override the `GetElement` function, as in the example below.

```
// Returns the class element by looking up the CRC value of the element.
// Returns null if the element with the specified name can't be found.
const SerializeContext::ClassElement* GetElement(u32 elementNameCrc) const override
{
    if (elementNameCrc == m_classElement.m_nameCrc)
    {
        return &m_classElement;
    }
    return nullptr;
}
// The following GetElement method uses the supplied DataElement object to lookup the ClassElement with the supplied parameter. Returns true if it finds a ClassElement.
bool GetElement(SerializeContext::ClassElement& classElement, const SerializeContext::DataElement& dataElement) const override
{
    if (dataElement.m_nameCrc == m_classElement.m_nameCrc)
    {
        classElement = m_classElement;
        return true;
    }
    return false;
}
```

Here is an illustration of how you can override the `EnumElement` method so that the enumerated elements are declared. Once they are enumerated, saving them becomes possible.

```
/// Enumerate elements in the array.
/// The ElementCB callback enumerates the children of the elements in the array.
/// By invoking the callback on an element, the enumeration continues down the path for that element.
void EnumElements(void* instance, const ElementCB& cb) override
{
    T* arrayPtr = reinterpret_cast<T*>(instance);
    typename T::iterator it = arrayPtr->begin();
    typename T::iterator end = arrayPtr->end();
    for (; it != end; ++it)
    {
        ValueType* valuePtr = &*it;
        if (!cb(valuePtr, m_classElement.m_typeId, m_classElement.m_genericClassInfo ? m_classElement.m_genericClassInfo->GetClassData() : nullptr, &m_classElement))
        {
            break;
        }
    }
}
```

So that a template can be edited within Lumberyard Editor along with the reflected property editor, override the constraint functions shown below:

```
// The following code defines the characteristics of the container that is serialized.
// The editing facilities use this information to determine how to edit the elements within the container.

/// Return the number of elements in the container.
size_t  Size(void* instance) const override
{
    const T* arrayPtr = reinterpret_cast<const T*>(instance);
    return arrayPtr->size();
}
/// Return the capacity of the container. Return 0 for objects without fixed capacity.
size_t Capacity(void* instance) const override
{
    (void)instance;
    return 0;
}

/// Return true if the element pointers do not change when the element is added to or removed from the container. If false, you MUST enumerate all elements.
bool    IsStableElements() const override           { return IsStableIterators; }

/// Return true if the container has a fixed size; otherwise false.
bool    IsFixedSize() const override                { return false; }

/// Return true if the container has a fixed capacity; otherwise false.
bool    IsFixedCapacity() const override            { return false; }

/// Return true if the container is a smart pointer.
bool    IsSmartPointer() const override             { return false; }

/// Return true if the elements can be retrieved by index.
bool    CanAccessElementsByIndex() const override   { return false; }
```

**Notes**
+ With `IsFixedSize` and `IsFixedCapacity` both set to false, the property editor exposes plus (+) and minus (–) buttons that let you append or delete elements from the data container.
+ With `IsSmartPointer` set to false, adding an element to the data container does not spin up an instance of the `SmartPointer` type.
+ With `CanAccessElementsByIndex` set to false, the serialization system decides whether memory must be allocated for new elements. For fixed-size containers such as `AZStd::array`, `AZStd::pair`, and `AZStd::tuple`, `CanAccessElementsByIndex` is true because storage for their elements is already reserved.

So that an element can be loaded into the template class instance, override the `ReserveElement`, `StoreElement`, and `RemoveElements` functions, following the sample below.

```
/// Use the reserve element function.
/// The reserve element function allows creation of the element on the data container instance.
/// The following code serializes an element and returns an address to the reserved element.
void*   ReserveElement(void* instance, const SerializeContext::ClassElement* classElement) override
{
    (void)classElement;
    T* arrayPtr = reinterpret_cast<T*>(instance);
    arrayPtr->push_back();
    return &arrayPtr->back();
}
/// Use the GetElementByIndex function to get an element's address by its index.
// Call this function before the element is loaded.
void*   GetElementByIndex(void* instance, const SerializeContext::ClassElement* classElement, size_t index) override
{
    (void)instance;
    (void)classElement;
    (void)index;
    return nullptr;
}
/// Use the store element function.
void    StoreElement(void* instance, void* element) override
{
    (void)instance;
    (void)element;
    // Do nothing; you have already pushed the element.
    // However, you can assert and check if the element belongs to the container.
}
/// Remove the element from the container.
/// This also deletes the memory associated with the element.
bool    RemoveElement(void* instance, const void* element, SerializeContext* deletePointerDataContext) override
{
    T* arrayPtr = reinterpret_cast<T*>(instance);
    for (typename T::iterator it = arrayPtr->begin(); it != arrayPtr->end(); ++it)
    {
        void* arrayElement = &(*it);
        if (arrayElement == element)
        {
            if (deletePointerDataContext)
            {
                DeletePointerData(deletePointerDataContext, &m_classElement, arrayElement);
            }
            arrayPtr->erase(it);
            return true;
        }
    }
    return false;
}
/// Remove elements (remove an array of elements) whether the container is stable or not. Stability can be tested by IsStableElements.
size_t  RemoveElements(void* instance, const void** elements, size_t numElements, SerializeContext* deletePointerDataContext) override
{
    if (numElements == 0)
    {
        return 0;
    }
    size_t numRemoved = 0;
    // Handle the case when the container does not have stable elements.
    if (!IsStableIterators)
    {
        // If the elements are in order, you can remove all of them from the container.
        // Otherwise, they must be sorted again locally (not done in this example).
        // Or, ask the user to pass the elements in order and remove the first N possible in order.
        for (size_t i = 1; i < numElements; ++i)
        {
            if (elements[i - 1] >= elements[i])
            {
                AZ_TracePrintf("Serialization", "RemoveElements for AZStd::vector will perform optimally when the elements (addresses) are sorted in accending order!");
                numElements = i;
            }
        }
        // Traverse the vector in reverse order, and then addresses of elements that should not change.
        for (int i = static_cast<int>(numElements); i >= 0; --i)
        {
            if (RemoveElement(instance, elements[i], deletePointerDataContext))
            {
                ++numRemoved;
            }
        }
    }
    else
    {
        for (size_t i = 0; i < numElements; ++i)
        {
            if (RemoveElement(instance, elements[i], deletePointerDataContext))
            {
                ++numRemoved;
            }
        }
    }
    return numRemoved;
}
/// Clear elements in the instance.
void    ClearElements(void* instance, SerializeContext* deletePointerDataContext) override
{
    T* arrayPtr = reinterpret_cast<T*>(instance);
    if (deletePointerDataContext)
    {
        for (typename T::iterator it = arrayPtr->begin(); it != arrayPtr->end(); ++it)
        {
            DeletePointerData(deletePointerDataContext, &m_classElement, &(*it));
        }
    }
    arrayPtr->clear();
}
```

### Using the DataContainer to Serialize a Template Class

Once a data container is in place, it becomes the mechanism for serializing a particular type. As an illustration, serializing the templated `AZStd::vector<T>,` requires that you serialize `SerializeGenericTypeInfo<T>` for `AZStd::vector`. Building the class data structure relies on the following `Create<ContainerType>` function:

```
SerializeContext::ClassData::Create<ContainerType>("AZStd::vector", GetSpecializedTypeId(), Internal::NullFactory::GetInstance(), nullptr, &m_containerStorage);
```

The table that follows walks through each parameter of the `Create<ContainerType>` function.

| Parameter | Description |
| --- | --- |
| "AZStd::vector" | Provides the human-readable class name as it appears within a JSON or XML stream. |
| GetSpecializedTypeId() | Produces an ID so that distinct types can each be serialized. As an example, an AZStd::vector of integers is treated as a separate serializable type from an AZStd::vector of floats. That unique ID comes from combining the AZStd::vector template type with its contained type T. |
| Internal::NullFactory::GetInstance() | NullFactory keeps heap memory from being consumed when creating an AZStd::vector. When you need to load an AZStd::vector element of a pointer type, swap this for Serialize::InstanceFactory<AZStd::vector<T,A>>. |
| nullptr | This represents the Serializer parameter. Since serialization runs through a data container here, you leave this as nullptr. |
| &m_containerStorage | An AZStdBasicContainer named m_containerStorage that ClassData relies on to serialize the AZStd::vector element array. |

The code sample below applies the `Create<ContainerType>` function to wire up serialization for the templated `AZStd::vector<T>`.

```
/// Generic serialization example for AZStd::vector.
template<class T, class A>
struct SerializeGenericTypeInfo< AZStd::vector<T, A> >
{
    typedef typename AZStd::vector<T, A> ContainerType;
    class GenericClassInfoVector
        : public GenericClassInfo
    {
    public:
        AZ_TYPE_INFO(GenericClassInfoVector, "{2BADE35A-6F1B-4698-B2BC-3373D010020C}");
        GenericClassInfoVector()
        {
            // The following code creates the ClassData structure that specifies how an element is serialized.
            m_classData = SerializeContext::ClassData::Create<ContainerType>("AZStd::vector", GetSpecializedTypeId(), Internal::NullFactory::GetInstance(), nullptr, &m_containerStorage);
        }
        SerializeContext::ClassData* GetClassData() override
        {
            return &m_classData;
        }
        size_t GetNumTemplatedArguments() override
        {
            return 1;
        }
        const Uuid& GetTemplatedTypeId(size_t element) override
        {
            (void)element;
            return SerializeGenericTypeInfo<T>::GetClassTypeId();
        }
        const Uuid& GetSpecializedTypeId() const override
        {
            return azrtti_typeid<ContainerType>();
        }
        const Uuid& GetGenericTypeId() const override
        {
            return TYPEINFO_Uuid();
        }
        void Reflect(SerializeContext* serializeContext)
        {
            if (serializeContext)
            {
                serializeContext->RegisterGenericClassInfo(GetSpecializedTypeId(), this, &AnyTypeInfoConcept<ContainerType>::CreateAny);
                if (GenericClassInfo* containerGenericClassInfo = m_containerStorage.m_classElement.m_genericClassInfo)
                {
                    containerGenericClassInfo->Reflect(serializeContext);
                }
            }
        }
        static GenericClassInfoVector* Instance()
        {
            static GenericClassInfoVector s_instance;
            return &s_instance;
        }
        Internal::AZStdBasicContainer<ContainerType, false> m_containerStorage;
        SerializeContext::ClassData m_classData;
    };
    static GenericClassInfo* GetGenericInfo()
    {
        return GenericClassInfoVector::Instance();
    }
    static const Uuid& GetClassTypeId()
    {
        return GenericClassInfoVector::Instance()->m_classData.m_typeId;
    }
};
```

### Events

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

### Data Overlays

During serialization, the serialization context can feed in data drawn from somewhere outside the object itself. Such outside data sources go by the name *data overlays*.

Building a data overlay means implementing an [EBus](ebus-intro.md) that carries the serialized data. The sample below is the code that runs unit testing for the data overlay feature (`\dev\Code\Framework\AzCore\Tests\Serialization.cpp`):

```
struct DataOverlayTestStruct
{
	AZ_TYPE_INFO(DataOverlayTestStruct, "{AD843B4D-0D08-4CE0-99F9-7E4E1EAD5984}");
       AZ_CLASS_ALLOCATOR(DataOverlayTestStruct, AZ::SystemAllocator, 0);
		DataOverlayTestStruct()
		: m_int(0)
		, m_ptr(nullptr) {}
	int                     m_int;
	AZStd::vector<int>      m_intVector;
	DataOverlayTestStruct*  m_ptr;
};
```

Within `DataOverlayTestStruct` are the data fields that get reflected so they can be serialized:

```
serializeContext.Class<DataOverlayTestStruct>()
                  ->Field("int", &DataOverlayTestStruct::m_int)
                  ->Field("intVector", &DataOverlayTestStruct::m_intVector)
                  ->Field("pointer", &DataOverlayTestStruct::m_ptr);
```

The next piece is the data overlay provider, which stands in for the data source being layered into the serialized data.

A sample data overlay provider appears in the code below:

```
class DataOverlayProviderExample
	: public DataOverlayProviderBus::Handler
{
public:
	static DataOverlayProviderId    GetProviderId() { return AZ_CRC("DataOverlayProviderExample", 0x60dafdbd); }
	static u32                      GetIntToken() { return AZ_CRC("int_data", 0xd74868f3); }
	static u32                      GetVectorToken() { return AZ_CRC("vector_data", 0x0aca20c0); }
	static u32                      GetPointerToken() { return AZ_CRC("pointer_data", 0xa46a746e); }
	DataOverlayProviderExample()
	{
		m_ptrData.m_int = 5;
		m_ptrData.m_intVector.push_back(1);
		m_ptrData.m_ptr = nullptr;
		m_data.m_int = 3;
		m_data.m_intVector.push_back(10);
		m_data.m_intVector.push_back(20);
		m_data.m_intVector.push_back(30);
		m_data.m_ptr = &m_ptrData;
	}
	void FillOverlayData(DataOverlayTarget* dest, const DataOverlayToken& dataToken) override
	{
		if (*reinterpret_cast<const u32*>(dataToken.m_dataUri.data()) == GetIntToken())
		{
			dest->SetData(m_data.m_int);
		}
		else if (*reinterpret_cast<const u32*>(dataToken.m_dataUri.data()) == GetVectorToken())
		{
			dest->SetData(m_data.m_intVector);
		}
		else if (*reinterpret_cast<const u32*>(dataToken.m_dataUri.data()) == GetPointerToken())
		{
			dest->SetData(*m_data.m_ptr);
		}
	}
	DataOverlayTestStruct   m_data;
	DataOverlayTestStruct   m_ptrData;
};
```

For the reflected `DataOverlayTestStruct` source data fields, `DataOverlayProviderExample` relies on the `Crc32` ID. The sample then provides the `DataOverlayProviderBus::Handler` `FillOverlayData` function, which is where the overlay of the data actually takes place. Carried inside the `DataOverlayToken` is the ID of whichever field is being serialized. Whenever that ID lines up with a field you intend to overlay, `DataOverlayTarget` becomes the means of setting the data.
