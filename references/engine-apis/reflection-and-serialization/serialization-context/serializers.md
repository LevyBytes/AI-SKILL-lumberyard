# Serialization Context: Serializers, Data Containers

<a id="source-serializers"></a> <a id="source-data-containers"></a>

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


Prerequisites: [owning section or bus context](fields.md).
