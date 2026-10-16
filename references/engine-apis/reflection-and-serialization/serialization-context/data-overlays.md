# Serialization Context: Data Overlays

<a id="source-data-overlays"></a>

During serialization, the serialization context can feed in data drawn from somewhere outside the object itself. Such outside data sources go by the name *data overlays*.

Building a data overlay means implementing an [EBus](../behavior-context/enums.md) that carries the serialized data. The sample below is the code that runs unit testing for the data overlay feature (`\dev\Code\Framework\AzCore\Tests\Serialization.cpp`):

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

Prerequisites: [owning section or bus context](fields.md).
