# Metastream Gem: Controlling the HTTP Server, Exposing Data, Add to Cache

<a id="source-controlling-the-http-server"></a> <a id="source-exposing-data"></a> <a id="source-add-to-cache"></a>

To bring the HTTP server up, the Metastream Gem uses the following API:

```
bool result; // True when the server is successfully started, false when an error occurs.
Metastream::MetastreamRequestBus::BroadcastResult(result,&Metastream::MetastreamRequests::StartHTTPServer);
```

Trying to start the HTTP server while it's already up does nothing, and the call comes back true.

To take the HTTP server down, the Metastream Gem uses the following API:

```
Metastream::MetastreamRequestBus::Broadcast(&Metastream::MetastreamRequests::StopHTTPServer);
```

Trying to stop a server that isn't running does nothing.

#### Exposing Data

Through the EBus system, the Metastream Gem offers a straightforward API for publishing in-game data. The values land where [Accessing Data through the HTTP API](accessing-data-through-the-http-api.md) describes. At present the API handles UTF8 strings, bools, Vec3, doubles, and both signed and unsigned 64-bit values. Because the EBus system wants these calls kept discrete, the API lets you push values into objects and/or arrays and the cache — a fully flexible way to hand data off to a web client.

#### Add to Cache

To add an object to the root cache, use the following syntax:

```
void MetastreamRequests::AddStringToCache(const char* table, const char* key, const char* value)
void MetastreamRequests::AddBoolToCache(const char* table, const char* key, bool value)
void MetastreamRequests::AddVec3ToCache(const char* table, const char* key, const Vec3 & value)
void MetastreamRequests::AddDoubleToCache(const char* table, const char* key, double value)
void MetastreamRequests::AddUnsigned64ToCache(const char* table, const char* key, AZ::u64 value)
void MetastreamRequests::AddSigned64ToCache(const char* table, const char* key, AZ::s64 value)
void MetastreamRequests::AddArrayToCache(const char* table, const char* key, const char* arrayName)
void MetastreamRequests::AddObjectToCache(const char* table, const char* key, const char* objectName)
```

Definitions for the parameters listed:

`table`
The table's name.

`key`
The key's name.

`value`
What to add. An existing value gets updated. A bool shows up in the `JSON` doc as `true` or `false`; signed, unsigned, and double values become JSON numbers; strings are UTF8 and are escaped where needed.

`arrayName`
Which array to add. With no array present, an empty one is added. After it lands in the cache, the array is removed.

`objectName`
Which object to add. With no object present, a NULL object is added. After it lands in the cache, the object is removed.

Not one of the above returns a value.
