# RAD Telemetry Gem: RAD Telemetry Gem, Instrumenting Your Code, Capturing with RAD Telemetry

<a id="source-rad-telemetry-gem"></a> <a id="source-rad-telemetry-gem-1"></a> <a id="source-instrumenting-your-code"></a> <a id="source-capturing-with-rad-telemetry"></a>

RAD Telemetry 3, from [RAD Game Tools], is a middleware product for instrumentation-based profiling and performance visualization. For licensees of RAD Telemetry, the RAD Telemetry Gem wires that product into Lumberyard as a ready-made RAD Telemetry 3 integration.

Think of this gem as a reference for hooking any instrumentation-based profiler into the engine. Nothing stops you from authoring your own gem around a different profiler while still reusing Lumberyard's built-in performance markers. The `Profiler.h` file under `/dev/Code/Framework/AzCore/AzCore/Debug` shows exactly how the RAD Telemetry Gem hooks into those existing markers.

**Note**
When the gem is turned off, or when the RAD redistributables for a given platform are missing, the profiling instrumentation simply falls back to compiling against Lumberyard's own performance markers.

**To enable the RAD Telemetry Gem**

1. Unpack the Telemetry redistributables you obtained from RAD Game Tools into `/Gems/RADTelemetry/External`. The result should mirror RAD's own layout, with these subdirectories:
   + `Dll`
   + `Lib`
   + `Include`
   + `Docs`
**Note**
On platforms where filenames are case-sensitive, remember that each of the subdirectory names listed above begins with a capital letter.
To build a project with this gem active, the target platform's static `lib` file has to be present in the `Gems\RADTelemetry\External\Lib` directory. Waf then builds with `AZ_PROFILE_TELEMETRY` defined globally and links the RAD Telemetry libraries for that platform. To support more platforms, edit `rad_telemetry.json` (found under `Gems\RADTelemetry\3rdParty`).

1. Unpack the RAD Telemetry Tools into `/Gems/RADTelemetry/Tools`. That set should contain `telemetry.exe` together with the license file you received from RAD.

1. Turn the RAD Telemetry Gem on for your project with the [**Project Configurator** to enable](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md). Like every gem, it has to be enabled per project — gems are never enabled globally.

1. [Build your project](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/game-build-intro.md). RAD Telemetry only becomes active when you build with `[`profile` (preferred) or `debug`](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/game-build-intro.md)`.

### Instrumenting Your Code

Alongside the gem, Lumberyard adds a family of scoped performance markers:
+ `AZ_PROFILE_FUNCTION` – Wraps a whole function, deriving the performance event name from the function name automatically.
+ `AZ_PROFILE_SCOPE` – Wraps a chosen local scope inside a function; here you supply the name yourself.
+ `AZ_PROFILE_SCOPE_DYNAMIC` – Builds a performance event name at runtime from a `printf`-style format string. Reach for the dynamic variant only when needed, since copying and transmitting the string over the network can add overhead.

Each scoped marker is really an object whose construction fires a `start` event and whose destruction fires a `stop` event, so early returns take care of themselves. Marking up code with the `AZ_PROFILE` events is the recommended approach, because it also lets you switch over to Driller for an alternative view of the profiling data.

Lumberyard additionally carries these older performance event markers:
+ `PROFILE_FUNCTION`
+ `PROFILE_FRAME`

### Capturing with RAD Telemetry

Consult the [RAD Telemetry] documentation for full details; the outline below covers the essentials.

**To capture with RAD Telemetry**

1. Establish the console variables that drive the RAD Telemetry capture, either through a configuration file or by typing them into the console while the game runs.

Every RAD Telemetry console variable is prefixed with `radtm_` — for instance `radtm_Address` and `radtm_Port` when your Telemetry server lives on a separate machine. Those variables are declared in `RADTelemetryModule.cpp`, and you are free to extend them to fit how you want to profile your title.

1. Start the RAD Telemetry server with either `telemetry.exe` or the standalone telemetry server.

1. Kick off a capture by issuing `radtm_ToggleEnabled`. You can also trigger it at launch by passing `+radtm_ToggleEnabled` on the command line.

1. End the session by running `radtm_ToggleEnabled` once more from the console or the remote console, or by terminating the game process. Because captures swell rapidly with the current instrumentation, it helps to keep them tight around the performance scenario you care about (ideally under 30 seconds).

1. Open your capture in the Telemetry visualizer (`telemetry.exe`) to study it.
