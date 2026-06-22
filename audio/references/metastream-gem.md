# Metastream Gem, Microphone Gem, Creating A Gem From The Command Line

> Lumberyard Audio (Wwise, ATL) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Metastream Gem; Microphone Gem; Creating a Gem from the Command Line.

## Metastream Gem

### Metastream Gem

Twitch Metastream lets a broadcaster dress up their stream with overlays carrying stats and events pulled from the running game session. Any web-authoring tool — Dreamweaver, CoffeeCup, or another — can be used to write custom HTML5 pages that govern each overlay's information, graphics, layout, and behaviour. The upshot is more refined, interactive viewing on whatever streaming service the broadcaster prefers, in the spirit of professional Esports and television coverage.

Among the kinds of detail an overlay might show:
+ Character art
+ Character strengths and weaknesses
+ Player standings
+ Stats for two leaders in a match
+ Gold collected
+ Kills, deaths, and assists
+ Damage dealt

A broadcaster can flip between graphic overlays cued to in-game events. They might also adopt a picture-in-picture layout to surface supporting details like a minimap and live team stats.

Letting broadcasters tap Twitch Metastream takes two steps:

1. Switch the Metastream gem on in your project.

1. Drop in a single line of code for every event you want broadcasters to reach.

**Note**
Windows is the only platform Twitch Metastream runs on.

### Adding the Metastream Gem

Switching the Metastream gem on in your project brings up the local HTTP Metastream server that ships with Lumberyard.

To enable the Metastream gem, see [Enabling Gems](gems-system-using-project-configurator.md).

### Setting Options for the HTTP Server

Once Metastream is on, an HTTP server gets baked into the game client and becomes the gateway to the data you expose. The options below can be set on that server.

**`metastream_enabled`**
A read-only console variable (CVAR) reporting the embedded HTTP server's current state. `0` = disabled. `1` = enabled.

**`metastream_serverOptions`**
Sets the embedded HTTP server's options, given as semicolon-separated `key=value` pairs.
Should a key or value itself need a semicolon ';' or an equals '=', stand in the `$semi` or `$equ` macro.
The embedded server is built on CivetWeb. The complete option list is in the CivetWeb user manual.

On security grounds, these CivetWeb options are disregarded:
+ `enable_directory_listing`
+ `cgi_interpreter`
+ `run_as_user`
+ `put_delete_auth_file`

Whatever files you drop into the document root get served by the HTTP server. See [Accessing Data through the HTTP API](#gems-system-metastream-data-http-api).

You can also use the following console commands:

`metastream_start`
Starts the embedded HTTP server

`metastream_stop`
Stops the embedded HTTP server

### Exposing Data through Metastream

The C++ API is how Metastream surfaces data.

### C++ API

#### Controlling the HTTP Server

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

Through the EBus system, the Metastream Gem offers a straightforward API for publishing in-game data. The values land where [Accessing Data through the HTTP API](#gems-system-metastream-data-http-api) describes. At present the API handles UTF8 strings, bools, Vec3, doubles, and both signed and unsigned 64-bit values. Because the EBus system wants these calls kept discrete, the API lets you push values into objects and/or arrays and the cache — a fully flexible way to hand data off to a web client.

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

#### Add to Array

To add an object to an array, use the following syntax:

```
void MetastreamRequests::AddStringToArray(const char* table, const char* arrayName, const char* value)
void MetastreamRequests::AddBoolToArray(const char* table, const char* arrayName, bool value)
void MetastreamRequests::AddVec3ToArray(const char* table, const char* arrayName, const Vec3 & value)
void MetastreamRequests::AddDoubleToArray(const char* table, const char* arrayName, double value)
void MetastreamRequests::AddUnsigned64ToArray(const char* table, const char* arrayName, AZ::u64 value)
void MetastreamRequests::AddSigned64ToArray(const char* table, const char* arrayName, AZ::s64 value)
void MetastreamRequests::AddObjectToArray(const char* table, const char* destArrayName, const char* sourceObjectName)
```

Definitions for the parameters listed:

`table`
The table's name.

`arrayName`
Which array to add. With no array present, an empty one is added. After it lands in the cache, the array is removed.

`value`
What to push into the array. A bool shows up in the JSON doc as `true` or `false`; signed, unsigned, and double values become JSON numbers; strings are UTF8 and are escaped where needed.

`arrayName`
Which array to add to. If none exists, one is built.

`destArrayName`
Which destination array to add to. If none exists, one is built.

`sourceObjectName`
Which object to push into the array. With no object present, a NULL object is added. After it lands in the cache, the object is removed.

Not one of the above returns a value.

#### Add to Object

To add an object to an object, use the following syntax:

```
void MetastreamRequests::AddArrayToObject(const char* table, const char* destObjectName, const char* key, const char* srcArrayName)
void MetastreamRequests::AddObjectToObject(const char* table, const char* destObjectName, const char* key, const char* sourceObjectName)
void MetastreamRequests::AddStringToObject(const char* table, const char* objectName, const char* key, const char* value)
void MetastreamRequests::AddBoolToObject(const char* table, const char* objectName, const char* key, bool value)
void MetastreamRequests::AddVec3ToObject(const char* table, const char* objectName, const char* key, const Vec3 & value)
void MetastreamRequests::AddDoubleToObject(const char* table, const char* objectName, const char* key, double value)
void MetastreamRequests::AddUnsigned64ToObject(const char* table, const char* objectName, const char* key, AZ::u64 value)
void MetastreamRequests::AddSigned64ToObject(const char* table, const char* objectName, const char* key, AZ::s64 value)
```

Definitions for the parameters listed:

`table`
The table's name.

`key`
The key's name.

`objectName`
Which object to add. If none exists, one is built.

`value`
What to add. An existing value gets updated. A bool shows up in the JSON doc as `true` or `false`; signed, unsigned, and double values become JSON numbers; strings are UTF8 and are escaped where needed.

`srcArrayName`
Which array to add to. If none exists, one is built. Once it's added to the object, the array is removed.

`sourceObjectName`
Which object to add. With no object present, a NULL object is added. After it lands in the cache, the object is removed.

Not one of the above returns a value.

#### Examples

Here's how the Metastream C++ API looks in use within a project:

```
Metastream::MetastreamRequestBus::Broadcast(&Metastream::MetastreamRequestBus::Events::AddToCache, table, key, value);
```

**Note**
Anything you put in the cache ought to be JSON compliant. For information, see the [JSON RFC].

This next sample reflects system information: every piece of data is gathered onto an object named `sysInfo`, which is then committed to the cache under `systeminfo`.

Compound object:

```
Metastream::MetastreamRequestBus::Broadcast(
    &Metastream::MetastreamRequestBus::Events::AddUnsigned64ToObject,
    kDataBaseName.c_str(), "sysInfo",  "drivespace", GetFreeDriveSpace());

Metastream::MetastreamRequestBus::Broadcast(
    &Metastream::MetastreamRequestBus::Events::AddUnsigned64ToObject,
    kDataBaseName.c_str(),  "sysInfo",  "memoryload", GetMemoryLoad());

Metastream::MetastreamRequestBus::Broadcast(
    &Metastream::MetastreamRequestBus::Events::AddDoubleToObject,
    kDataBaseName.c_str(),  "sysInfo",  "cpuloadsystem", GetCPULoadSystem());

Metastream::MetastreamRequestBus::Broadcast(
    &Metastream::MetastreamRequestBus::Events::AddDoubleToObject,
    kDataBaseName.c_str(),  "sysInfo",  "cpuloadprocess", GetCPULoadProcess());

Metastream::MetastreamRequestBus::Broadcast(
    &Metastream::MetastreamRequestBus::Events::AddUnsigned64ToObject,
    kDataBaseName.c_str(),  "sysInfo",  "tickcount", GetTickCount64());

Metastream::MetastreamRequestBus::Broadcast(
    &Metastream::MetastreamRequestBus::Events::AddObjectToCache,
    kDataBaseName.c_str(),  "systeminfo",  "sysInfo");
```

#### Metastream Lua Bindings

Since Lumberyard 1.10, Twitch Metastream reflects through the behavior context, which opens it up to Script Canvas and Lua.

These methods can be called from Lua:

```
-- Controlling the HTTP server:
MetastreamRequestBus.Broadcast.StartHTTPServer();
MetastreamRequestBus.Broadcast.StopHTTPServer();

-- Adding to the root cache directly:
MetastreamRequestBus.Broadcast.AddStringToCache(table, key, value);      -- where value is a string
MetastreamRequestBus.Broadcast.AddBoolToCache(table, key, value);        -- where value is a bool
MetastreamRequestBus.Broadcast.AddDoubleToCache(table, key, value);      -- where value is a double
MetastreamRequestBus.Broadcast.AddUnsigned64ToCache(table, key, value);  -- where value is an unsigned 64-bit number
MetastreamRequestBus.Broadcast.AddSigned64ToCache(table, key, value);    -- where value is a signed 64-bit number

MetastreamRequestBus.Broadcast.AddArrayToCache(table, key, arrayName);   -- where arrayName is the name of a temporary array (see below)
MetastreamRequestBus.Broadcast.AddObjectToCache(table, key, objectName); -- where objectName is the name of a temporary object (see below)

-- Adding to a temporary Array:
MetastreamRequestBus.Broadcast.AddStringToArray(table, arrayName, value);
MetastreamRequestBus.Broadcast.AddBoolToArray(table, arrayName, value);
MetastreamRequestBus.Broadcast.AddDoubleToArray(table, arrayName, value);
MetastreamRequestBus.Broadcast.AddUnsigned64ToArray(table, arrayName, value);
MetastreamRequestBus.Broadcast.AddSigned64ToArray(table, arrayName, value);
MetastreamRequestBus.Broadcast.AddObjectToArray(table, arrayName, objectName);

-- Adding to a temporary Object:
MetastreamRequestBus.Broadcast.AddStringToObject(table, objectName, key, value);
MetastreamRequestBus.Broadcast.AddBoolToObject(table, objectName, key, value);
MetastreamRequestBus.Broadcast.AddDoubleToObject(table, objectName, key, value);
MetastreamRequestBus.Broadcast.AddUnsigned64ToObject(table, objectName, key, value);
MetastreamRequestBus.Broadcast.AddSigned64ToObject(table, objectName, key, value);
MetastreamRequestBus.Broadcast.AddArrayToObject(table, objectName, key, arrayName);
MetastreamRequestBus.Broadcast.AddObjectToObject(table, objectName, key, objectName);
```

### Accessing Data through the HTTP API

Game data you've surfaced through Metastream is reachable via the HTTP API's Get requests, after which JavaScript can be used to work with it.

**`
Hands back a file out of the document root — HTML, JS, CSS, images, sounds, resources, or assets.
The data path is held back for Metastream's own data, so anything saved into `document_root/data/` stays unreachable.

**`
Hands back the set of Metastream tables holding `key=value` pairs.

**`
Hands back every Metastream key in the named table.
Grab several key-value pairs at once by giving the keys as a comma-separated list — for example, `

**`
Hands back the value of the named key in the named table.
Several `key=value` pairs can come back in one request when you separate the keys you want with commas. For example, 
To pull every key and value for a table: 

Data requests are returned in the following format:

****

| Request | Return |
| --- | --- |
| /data | { "tables": [ "table1", "table2", ... ] } |
| /data?table=table_name | { "keys": [ "key1", "key2", ... ] } |
| /data?table=table_name&key=key_name | { "key_name": value } |
| /data?table=table_name&key=keys_list | { "key1": value1, "key2": value2, ... } |

## Microphone Gem

### Microphone Gem

The [Cloud Canvas Speech Recognition Gem](gems-system-gem-aws-cloud-gems.md) depends on the Microphone Gem — so enabling Cloud Canvas Speech Recognition in the Project Configurator pulls the Microphone Gem in automatically.

You'll find the Microphone Gem's API at `\dev\Code\CryEngine\CryCommon\MicrophoneBus.h`.

This gem ties into a hardware recording device so you can grab an audio signal. Pick your default recording device at the OS level before launching the game or editor, then check your levels and tune the gain to match. With that done, the Microphone Gem latches onto the device when the application starts. Capture begins when you open a capturing session and ends when you close it.

Whoever consumes the mic data is expected to keep up with — or stay ahead of — the microphone's data rate. Consume too slowly and the captured stream falls steadily further behind real time.

As you pull samples, you can name the output format you want, and the conversion happens automatically.

Note the following:
+ Windows is the only platform supported right now.
+ For both microphone input and client output, only mono and stereo layouts work.
+ Samples must be linear PCM, in either 32-bit IEEE float or 16-bit signed integer form. Mics generally hand back float samples.
+ Run-time changes to the hardware setup — swapping the default recording device, for one — aren't accounted for.
+ Picking which device to attach to isn't available yet; the Microphone gem only ever binds to the default device.
+ Stick to one consumer. Pulling samples advances the read position in the internal buffers that hold the mic data, so if two clients both pull, each ends up with only fragments of the original.

## Creating a Gem from the Command Line

### Creating a Gem from the Command Line

Creating a gem can also be done from the command line. You're free to do this from either the command line itself or the [Project Configurator](gems-system-gems-creating-a-new-gem-projconf.md).

Adding a **Code & Assets** gem means you must [build your project](game-build-intro.md) afterward; an **Asset Only** gem needs no rebuild.

**To create a gem with the command line**

1. Launch a command-line prompt and change into the `lumberyard_version\dev\Bin64vc141` directory.

1. Run one of the commands below:
   + To make a **Code & Asset** gem — for a gem that holds both assets and code that acts on them:

```
     lmbr gems create MyNewGem
     ```
   + To make an **Assets Only** gem — for a gem that holds assets and nothing else:

```
     lmbr gems create MyNewGem -asset-only
     ```

1. Close the command line.

For both 'Assets Only' and 'Code & Assets' gems, the following directories and files appear in `\dev\gems\gem_name\`:
   + `Assets` – Directory of assets for your gem, such as materials, models, textures, and audio files. The AZ::IO system automatically includes this directory so that you can reference assets provided by your gem. For example, if you have a material file, `\Assets\materials\MyMaterial.mtl`, you can reference it in your code with the path `materials\MyMaterial.mtl`.
**Note**
If this directory isn't present, you can manually add it. If you don't have any assets in your gem, you can remove this folder.
   + `Gem.json` – Metadata for this gem. Don't modify the `Uuid` or `Name` fields. You can specify the following gem metadata fields:
     + `Version` – `n.n.n` (numerical values only).

Gem revision isn't supported, so you shouldn't plan to increment the revision after shipping the gem.
     + `DisplayName` – Friendly display name. Can contain spaces.
     + `Tags` – Searchable tags that are displayed in Project Configurator under the gem's summary. Enter this as a comma-separated list of strings.
     + `IconPath` – Path to the gem's display icon.
     + `Summary` – Detailed description of the gem. This parameter supports hyperlinks. To specify a hyperlink, use the following syntax:

```
       "Summary": "<a href=\"http:\/\/
       ```
     + `Dependencies` – You can specify a dependency on another gem or on an engine version. Edit the `_comment` metadata.

```
       "Dependencies": [
          {
              "Uuid": "540faf970c994668b5d02c66a39c6625",
              "VersionConstraints": [
                  ">1"
              ],
              "_comment": "zzzTestVer001"
          }
       ],
       ```
   + `preview.png` – Preview image displayed in the **Project Configurator** gem's list.

For 'Code & Assets' gems, the following files and directories are also created (in addition to the files listed above):
   + `Code\gem_name.waf_files` – Waf files json for your gem that specifies which files are built, how files should be combined into uber files, and how files are filtered in the Visual Studio Project.
   + `Code\gem_name_test.waf_files` – Additional files to include when building with the test specification.
   + `Code\wscript` – Waf wscript Python file that defines libraries and other build settings used by your gem.
   + `Code\Include\gem_name\gem_name_Bus.h` – Globally visible header that can be included by any project that uses your gem, or by other gems that depend on it. External code can call into your gem's module and receive events from your module through public event buses. Event buses allow simple and safe function calls between different modules of code.
   + `Code\Source\gem_nameModule.cpp` – Implementation of the `gem_nameModule`. Starting in Lumberyard 1.5, new gems are built around AZ modules. The default module registers one system component, the `gem_nameSystemComponent`.
   + `Code\Source\gem_nameSystemComponent.h` – Header for the `gem_nameSystemComponent` implementation. This component is registered by the `gem_nameModule` and is a handler for the `gem_nameBus`.
   + `Code\Source\gem_nameSystemComponent.cpp` – `gem_nameSystemComponent` implementation. Inside this component are the typical `Activate`, `Deactivate`, `Init`, and `Reflect` methods.
   + `Code\Source\StdAfx.cpp` – `Code\Source\StdAfx.h`
   + `Code\Tests\gem_nameTest.cpp`

1. If your gem carries the **Assets Only** label, no project build is required.

If instead your gem is a **Code & Assets** gem, you must [build your project](game-build-intro.md).
