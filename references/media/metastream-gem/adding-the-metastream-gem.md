# Metastream Gem: Metastream Gem, Adding the Metastream Gem, Setting Options for the HTTP Server, Exposing Data through Metastream, C++ API

<a id="source-metastream-gem"></a> <a id="source-metastream-gem-1"></a> <a id="source-adding-the-metastream-gem"></a> <a id="source-setting-options-for-the-http-server"></a> <a id="source-exposing-data-through-metastream"></a> <a id="source-c-api"></a>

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

To enable the Metastream gem, see [Enabling Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-using-project-configurator.md).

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

Whatever files you drop into the document root get served by the HTTP server. See [Accessing Data through the HTTP API](accessing-data-through-the-http-api.md).

You can also use the following console commands:

`metastream_start`
Starts the embedded HTTP server

`metastream_stop`
Stops the embedded HTTP server

### Exposing Data through Metastream

The C++ API is how Metastream surfaces data.

### C++ API
