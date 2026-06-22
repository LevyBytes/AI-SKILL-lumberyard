# Websockets Gem, Get Moon Latitude, Get Moon Longitude, Get Speed ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Websockets Gem; Get Moon Latitude; Get Moon Longitude; Get Speed; Get Sun Latitude; Get Sun Longitude; Get Time; Get Wind Direction; HttpRequestor Gem; Tutorials: Importing FBX Files as Actors and Motions; Interactive Element Controls; Adding IP Addresses to Allow Access to the Asset Processor and Remote Console; Design Considerations for Creating Mobile Games Using Lumberyard; Updating Graphics Settings for Android and iOS.

## Websockets Gem

### Websockets Gem

The Websockets Gem offers a straightforward path to building WebSocket clients for your Lumberyard games and projects. Through it you connect to WebSocket servers and exploit the full-duplex communication they offer.

The gem is structured to slot in whatever platform-specific library a given target needs. Each platform is split out and kept separate, which makes it quick to add new libraries and features or to swap aging tools for fresher ones. On Windows and Linux it leans on a well-established WebSocket library, **WebSocket++**, bundled right in.

Riding on the **WebSocket protocol**, the gem builds clients that connect to existing WebSocket servers. Its bus system lets you open several WebSocket connections at once and then send and receive messages across them.

**Websocket Requests Bus**
The Websocket Request bus is the main way you interact with the gem. These functions are on offer:
+ **CreateClient** – Hands back the one-off connection instance that the remaining buses then operate on. Three arguments go in:

1. The address of the WebSocket server.

1. The handler that fields incoming messages (an `OnMessage` function).

1. The connection's type; left unspecified, it falls back to `Secure`.
+ **IsConnectionOpen** – Reports whether the connection is currently open. Because WebSockets connections stay open by nature, there's no timeout to check for and no ping to wait on — you can confirm them right away.
+ **SendWebsocketMessage** – Pushes strings to the server you're targeting.
+ **SendWebsocketMessageBinary** – Pushes a binary stream to that same server.
+ **CloseWebsocket** – The convention is that you shut a WebSocket down yourself before the program wraps up, for a tidy exit. The system will handle it automatically when you don't, yet doing it deliberately is the recommendation — particularly when you're opening several connections together — so that no socket lingers open without cause.

**Tip**
For a usage example of these functions, look at the source of the Twitch Chat gem, found in `dev\Gems\TwitchChatPlay\`.

**IWebsocketClient**
The IWebsocketClient class is the interface underpinning the whole Websockets Gem. It exposes a direct line to each individual WebSocket connection for anyone who'd rather skip the bus system where raw speed matters most. Once a connection exists, it delivers everything the bus system does, minus the overhead.

**SecureWebsocketClient vs WebsocketClient**
The gem can spin up both secure and ordinary WebSocket clients, defaulting to secure connections. Secure WebSocket connections wrap client-server traffic in OpenSSL (Transport Layer Security), using the standard that ships with Lumberyard.

**OnMessage Function**
Every WebSocket connection needs a message-handler function to take in messages arriving from the server. The `OnMessage` function interface gives you an easy way to supply that handler. Hand it a function pointer or lambda matching the signature `void (AZ::string_view)` and your own custom functions can field the responses, as the example below shows:

```
Websockets::OnMessage messageFunc = [this](const AZStd::string_view message)
    {
        HandleResponses(message);
    };
```

### Known Issues

Keep these known issues in mind while using the gem:

1. Amazon GameLift and the Websockets Gem don't currently get along. Both pull in **WebSocket++**, but GameLift's copy is far older. Under monolithic (release) builds, that mismatch triggers linker problems that crash the game when both are in play.

Pending a proper fix, a small tweak to the gem works around it: change the gem's **WebSocket++** version to live under a new namespace — for instance, rename the `websocketpp` namespace to `websocketppaz`.

## Get Moon Latitude

### Get Moon Latitude

Reports where the moon sits in latitude across the sky.

**Contents**
+ [Inputs](#get-moon-latitude-node-input)
+ [Outputs](#get-moon-latitude-node-output)

![getmoonlatitude, getmoonlatitudenode]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Latitude | Number | Current moon latitude. |

## Get Moon Longitude

### Get Moon Longitude

Reports where the moon sits in longitude across the sky.

**Contents**
+ [Inputs](#get-moon-longitude-node-input)
+ [Outputs](#get-moon-longitude-node-output)

![moonlongitude, getmoonlongitude, moonlongitudenode]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Longitude | Number | Current moon longitude. |

## Get Speed

### Get Speed

Hands back the multiplier that scales how fast the time of day advances. Its units are hours per second, so a setting of `1` cycles through a full day in 24 seconds.

**Contents**
+ [Inputs](#get-speed-input)
+ [Outputs](#get-speed-output)

![getspeed, getspeednode]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Speed | Number | Current speed multiplier that determines how quickly the time of day changes. |

## Get Sun Latitude

### Get Sun Latitude

Reports where the sun sits in latitude across the sky.

**Contents**
+ [Inputs](#get-sun-latitude-node-input)
+ [Outputs](#get-sun-latitude-node-output)

![getsunlatitude, getsunlatitudenode]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Latitude | Number | Current sun latitude. |

## Get Sun Longitude

### Get Sun Longitude

Reports where the sun sits in longitude across the sky.

**Contents**
+ [Inputs](#get-sun-longitude-node-input)
+ [Outputs](#get-sun-longitude-node-output)

![getsunlongitude, sunlongitudenode, getsunlongitudenode]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Longitude | Number | Current sun longitude. |

## Get Time

### Get Time

Hands back the level's current time of day. The value is a decimal between `0.0` and `24.0` — for instance, `13.75` corresponds to 1:45 P.M., while either `0.0` or `24.0` marks 12:00 A.M.

**Contents**
+ [Inputs](#get-time-input)
+ [Outputs](#get-time-output)

![gettime gettimenode, gettimeofdaynode]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Time | Number | Time of day in hours. Default value: `0` Valid values: `0.0` to `24.0` |

## Get Wind Direction

### Get Wind Direction

Hands back the heading of the global wind. How long the **Wind Direction** vector is tells you how strong that wind is.

**Contents**
+ [Inputs](#get-wind-direction-node-input)
+ [Outputs](#get-wind-direction-node-output)

![getwinddirection, winddirectionnode, getwinddirectionnode]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Wind Direction | Vector3 | Current global wind direction. |

## HttpRequestor Gem

### HttpRequestor Gem

The HttpRequestor gem lets you fire off asynchronous HTTP/HTTPS requests and receive the data back through a callback function you supply. Communication runs over the EBus, and every request it handles is asynchronous. For more information, see [Working with the Event Bus (EBus) system](ebus-intro.md).

**Note**
Only Windows supports this feature, and it takes the place of `CryAction::HttpRequest`.

**Topics**
+ [Getting Started](#http-requestor-gem-getting-started)
+ [C++ API Using `EBUS_EVENT`](#http-requestor-gem-c-api-ebus_event)
+ [Example](#http-requestor-gem-example)

### Getting Started

Before you can use the HttpRequestor gem, you have to enable it for your project.

**To enable the HttpRequestor gem**

1. In the [Project Configurator](configurator-intro.md), select your project, and then click **Enable Gems**.

1. In the list of gems, select the check box next to **HttpRequestor**.

1. Click **Save**.

1. Enter the following command to build your project.

```
   lmbr_waf configure
   ```

### C++ API Using `EBUS_EVENT`

The HttpRequestor gem splits its APIs into two groups — one for adding requests and another for adding text requests.

### AddRequest, AddRequestWithHeaders, AddRequestWithHeadersAndBody

The `AddRequest`, `AddRequestWithHeaders`, and `AddRequestWithHeadersAndBody` APIs let you fire generic HTTP requests at any website and get the returned data back as JSON. Whatever data comes back lands in the `callback` parameter.

#### Syntax

```
EBUS_EVENT(HttpRequestor::HttpRequestorRequestBus,AddRequest, URI, method, callback)
```

```
EBUS_EVENT(HttpRequestor::HttpRequestorRequestBus, AddRequestWithHeaders, URI, method, headers, callback)
```

```
EBUS_EVENT(HttpRequestor::HttpRequestorRequestBus, AddRequestWithHeadersAndBody, URI, method, headers, body, callback)
```

Every add request method needs a URI, a method, and a callback.

#### Parameters

****

| Parameter | Type | Description |
| --- | --- | --- |
| URI | AZStd::String | The fully qualified web address, in the following format: scheme:[//[user:password@]host[:port]][/]path[?query][#fragment] |
| method | Aws::Http::HttpMethod | The method type. The following values are supported: `HTTP_GET`, `HTTP_POST`, `HTTP_DELETE`, `HTTP_PUT`, `HTTP_HEAD`, and `HTTP_PATCH`. |
| callback |  | This function is called when the HTTP request is completed. The response body and code are present in the callback. |
| headers | HttpRequestor::Headers | The list of header fields for the HTTP request. |
| body | AZStd::String | Optional body to send with the request. |

Return: No return value.

### JSON Request Callback

This callback comes back from the `AddRequest`, `AddRequestWithHeaders`, and `AddRequestWithHeadersAndBody` methods.

```
void Callback(const Aws::Utils::Json::JsonValue& json, Aws::Http::HttpResponseCode responseCode);
```

#### Parameters

****

| Parameter | Type | Description |
| --- | --- | --- |
| json | Aws::Utils::Json::JsonValue | The JSON object. The life span of this object is valid only during the scope of the callback. |
| responseCode | Aws::Http::HttpResponseCode | The HTTP response code. |

Return: No return value.

### AddTextRequest, AddTextRequestWithHeaders, AddTextRequestWithHeadersAndBody

The `AddTextRequest`, `AddTextRequestWithHeaders`, and `AddTextRequestWithHeadersAndBody` APIs let you fire a generic HTTP request at any website and get the returned data back as a text string. Whatever data comes back lands in the `callback` parameter.

#### Syntax

```
EBUS_EVENT(HttpRequestor::HttpRequestorRequestBus, AddTextRequest, URI, method, callback)
```

```
EBUS_EVENT(HttpRequestor::HttpRequestorRequestBus, AddTextRequestWithHeaders, URI, method, headers, callback)
```

```
EBUS_EVENT(HttpRequestor::HttpRequestorRequestBus, AddTextRequestWithHeadersAndBody, URI, method, headers, body, callback)
```

Every add text request method needs a URI, a method, and a callback.

#### Parameters

****

| Parameter | Type | Description |
| --- | --- | --- |
| URI | AZStd::String | The fully qualified web address, in the following format: scheme:[//[user:password@]host[:port]][/]path[?query][#fragment] |
| method | Aws::Http::HttpMethod | The method type. The following values are supported: `HTTP_GET`, `HTTP_POST`, `HTTP_DELETE`, `HTTP_PUT`, `HTTP_HEAD`, and `HTTP_PATCH`. |
| callback |  | This function is called when the HTTP request is completed. The response body and code are present in the callback. |
| headers | HttpRequestor::Headers | The list of header fields for the HTTP request. |
| body | AZStd::String | Optional body to send with the request. |

Return: No return value.

### Text Request Callback

This callback comes back from the `AddTextRequest`, `AddTextRequestWithHeaders`, `AddTextRequestWithHeadersAndBody` methods.

```
void Callback(const AZStd::string& response, Aws::Http::HttpResponseCode responseCode);
```

#### Parameters

****

| Parameter | Type | Description |
| --- | --- | --- |
| response | AZStd::string& | The text returned from the server. The life span of this object is valid only during the scope of the callback. |
| responseCode | Aws::Http::HttpResponseCode | The HTTP response code. |

Return: No return value.

### Example

The example below leans on the Metastream C++ API to look up a gateway IP address.

```
EBUS_EVENT(HttpRequestor::HttpRequestorRequestBus, AddRequest, " Aws::Http::HttpMethod::HTTP_GET, [this](AXStd::string && data, Aws::Http::HttpResponseCode code)
{
     AZStd::string resultData = std::move(data);
     resultCode = code;

/* Upon success:
    **  resultCode = Aws::Http::HttpResponceCode::Ok
    **  resultData = "{"origin": "xxx.xxx.xxx.xxx"}"  /* Your IP will be displayed */
    */
 }));
```

## Tutorials: Importing FBX Files as Actors and Motions

### Tutorials: Importing FBX Files as Actors and Motions

For more information, see [Customize FBX asset export with FBX Settings](fbx-intro.md).

## Interactive Element Controls

### Interactive Element Controls

With an element in focus, hit **Enter** on the keyboard to interact with it.

Once an element becomes interactive, the controls below apply:
+ **Button** and **Checkbox** – Pressing **Enter** activates the button or toggles the check box, then hands control straight back to navigation. Once the action fires, the control no longer stays active.

+ **Slider** and **Scrollbox** – Move the slider or scroll box with the arrow keys or joystick. Hitting **Enter** sends you back to navigation.

+ **TextInput** – While it is active, the following apply (press **Enter** to return to navigation):
  + Arrow keys move the text cursor.
  + **Shift**+arrow keys selects text.
  + Alphanumeric keys type text at the cursor position.
  + **Ctrl+A** selects the entire text string.
  + **Backspace** deletes the character to the left of the cursor.
  + **Delete** deletes the character to the right of the cursor.

## Adding IP Addresses to Allow Access to the Asset Processor and Remote Console

### Adding IP Addresses to Allow Access to the Asset Processor and Remote Console

Lumberyard relies on the Asset Processor, a networked application, to turn source assets into assets the game engine can use. So that an external device can reach the Asset Processor, register that device's IP address (Android or iOS) in the **white_list** entry of the `bootstrap.cfg` file (found in the `lumberyard_version\dev` directory).

For sending commands to and reading output from a live game engine, Lumberyard provides the networked Universal Remote Console. To grant remote console access to a game instance running on your external device, add the IP address of the computer that hosts the remote console to the **log_RemoteConsoleAllowedAddresses** list in the matching configuration file (found in the `lumberyard_version\dev` directory):
+ Android – `system_android_es3.cfg`
+ iOS – `system_ios_ios.cfg`

Make these allowed-IP edits to the configuration file before pushing your game out to the external device.

## Design Considerations for Creating Mobile Games Using Lumberyard

### Design Considerations for Creating Mobile Games Using Lumberyard

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

Because Lumberyard runs across platforms, you can build your game without fixating on which platform(s) you ship to. That said, the sections below cover a few mobile-specific concerns, such as game logic, input, and the application lifecycle.

### Application Lifecycle

In the Project Configurator, Lumberyard ships a Process Life Management Gem demonstrating how to react to the various application lifecycle events — pausing the game, showing a modal splash screen, or doing whatever else is needed when your app loses focus. Connecting to the right EBus exposes system-specific events in C++, but Lumberyard also raises platform-agnostic events you can rely on across every supported platform.

****

| Lumberyard Application Lifecycle Events | [iOS] | [Android] |
| --- | --- | --- |
| OnApplicationConstrained | [applicationWillResignActive] | [onPause()] |
| OnApplicationUnconstrained | [applicationDidBecomeActive] | [onResume()] |
| OnApplicationSuspended | [applicationDidEnterBackground] | [onPause()] |
| OnApplicationResumed | [applicationWillEnterForeground] | [onResume()] |
| OnMobileApplicationWillTerminate | [applicationWillTerminate] | [onDestroy()] |
| OnMobileApplicationLowMemoryWarning | [applicationDidReceiveMemoryWarning] | [onLowMemory()] |

**To receive process lifecycle events in your game**

1. Derive your class from `AzFramework::ApplicationLifecycleEvents::Bus::Handler` (or `AzFramework::[Ios|Android|Windows]LifecycleEvents::Bus::Handler` for platform-specific events).

1. Override the functions corresponding to the events you wish to override:

```
   void OnApplicationConstrained(Event /*lastEvent*/) override;
   void OnApplicationUnconstrained(Event /*lastEvent*/) override;

void OnApplicationSuspended(Event /*lastEvent*/) override;
   void OnApplicationResumed(Event /*lastEvent*/) override
   ```

1. Connect to the event bus when you want to start listening for events (be sure to also disconnect when you no longer wish to receive them):

```
   ApplicationLifecycleEvents::Bus::Handler::BusConnect();
   ???
   ApplicationLifecycleEvents::Bus::Handler::BusDisconnect();
   ```

For a full working sample of subscribing and reacting to application events, look at the `Gems\ProcessLifeManagement\Code\Source\ProcessLifeManagementGem.h.cpp` directory.

## Updating Graphics Settings for Android and iOS

### Updating Graphics Settings for Android and iOS

For mobile hardware, Lumberyard offers low, medium, high, and very high graphics performance tiers. Within Lumberyard Editor you can switch the graphics settings to mimic Android and iOS devices. That makes it easy to visually verify your mobile games inside Lumberyard Editor as you develop.

### Updating Graphics Performance in Lumberyard Editor

Pick a graphics setting for Android or iOS through Lumberyard Editor's **Graphics Performance** menu.

**To update graphic settings in Lumberyard Editor**

1. From Lumberyard Editor, choose **Edit**, **Editor Settings**, **Graphics Performance**.

1. Choose **Android** or **iOS**, then pick a setting. For more, see [Editor Settings](lumberyard-editor-menus.md#lumberyard-editor-menus-config-spec).

![[Lumberyard Editor Graphics Performance menu for Android]]

Selecting a graphics performance setting updates the `r_GraphicsQuality` console variable on its own with a matching value:
+ Very High: `4`
+ High: `3`
+ Medium: `2`
+ Low: `1`

You can adjust the `r_GraphicsQuality` console variable's default in each OS configuration file. Those files live in the `lumberyard_version\dev\Cache\game_project\pc` directory.

**Example iOS Configuration File**
Below is a sample `system_ios_ios.cfg` file.

![[Example of the system_ios_ios.cfg configuration file]]

With `r_GraphicsQuality` set to **0**, the graphics performance tier is chosen automatically from the device model or total RAM. The mapping between mobile device models and graphics performance tiers lives in the `android_models.xml` and `ios_models.xml` files, in the `lumberyard_version\dev\Cache\game_project\pc\game_project\config` directory.

**Example**
Below is a sample `ios_models.xml` file.

![[Example of the ios_models.xml file]]

### Modifying Graphics Configuration Files

The **Graphics Settings** window in Lumberyard Editor lets you edit the graphics settings for each OS configuration file. You can likewise edit the configuration files across the low, medium, high, and very high graphics tiers.

**To modify a graphics configuration file**

1. From Lumberyard Editor, choose **Edit**, **Editor Settings**, **Graphics Settings**.

1. In the **Graphics Settings** window, for **Platform**, choose **Android** or **iOS** for the configuration file you intend to edit.
![[Platform drop-down list in the Graphics Settings window.]]

1. Adjust each parameter's graphics setting as needed.
![[Parameters for the iOS configuration file in the Graphics Settings window]]

1. Click **Save**.
**Note**
The configuration file is written to the `lumberyard_version\dev\game_project\Config` directory. Asset Processor ranks this configuration file's settings ahead of the engine's default configuration file, which sits in the `lumberyard_version\dev\Engine\Config` directory.
