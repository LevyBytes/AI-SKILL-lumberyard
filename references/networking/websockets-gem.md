# Websockets Gem: Websockets Gem, Get Moon Latitude, Get Moon Longitude, Get Speed ..., Overview, Websockets Gem, Known Issues

<a id="source-websockets-gem-get-moon-latitude-get-moon-longitude-get-speed-"></a> <a id="source-overview"></a> <a id="source-websockets-gem"></a> <a id="source-websockets-gem-1"></a> <a id="source-known-issues"></a>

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
