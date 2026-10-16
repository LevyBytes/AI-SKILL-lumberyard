# Profiler Tutorial

<a id="source-profiler-tutorial-resetting-the-transform-vr-islands-level-multiplayer-sample-gameplay-architecture-"></a> <a id="source-overview"></a> <a id="source-profiler-tutorial"></a> <a id="source-profiler-tutorial-1"></a> <a id="source-registering-your-application"></a> <a id="source-launching-profiler"></a> <a id="source-capturing-data"></a>

****
Still in preview, Profiler is subject to revision.

You can register an application within GridHub and then use Profiler to capture, inspect, play back, and export whatever data you gather.

**Topics**
+ [Registering Your Application](registering-your-application.md)
+ [Launching Profiler](registering-your-application.md)
+ [Capturing Data](registering-your-application.md)
+ [Inspecting Data](inspecting-data.md)
+ [Playing Back Data](inspecting-data.md)
+ [Exporting Data](exporting-data.md)

### Registering Your Application

For Profiler to pull information out of your application, the application has to be registered in GridHub first. Do that by adding `AzFramework::TargetManagementComponent` to the application's `SystemComponent`.

**Note**: This component already ships by default in Lumberyard's built-in applications.

### Launching Profiler

Profiler differs from many Lumberyard utilities in that it runs from its own executable.

**To launch profiler**
+ Run `Profiler.exe` out of the Lumberyard `dev\Bin64\` directory.
Illustration: Profiler initial window ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

### Capturing Data

Profiler runs in two primary modes: *capture mode* and *inspection mode*.

Capture mode is used by following the steps below.

**To capture data**

1. Click **Target**.
Illustration: Target button ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

Profiler lists the applications open to profiling:
Illustration: Applications available for profiling ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

1. Pick a target application.

Once a target is chosen, the target selector reflects the connection's state to that target. On your next Profiler launch, it picks your target for you automatically whenever it's reachable.
Illustration: Application selected for data capture ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

Horizontally, the window splits into channels that each have their own Profiler instances. A channel groups the Profiler instances tied to one specific system.

1. Each Profiler instance within a channel gets a distinct color, and a solid color means the instance is active:
Illustration: Active profiler instances ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

Click the color beside a Profiler instance. Once it's no longer solid, the Profiler instance has gone inactive:
Illustration: Inactive profiler instances ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

Clicking the color once more re-enables the display and reactivates the instance.

1. With a target chosen and your wanted Profiler instances selected, click **Capture**.
Illustration: Capture button ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

As soon as the capture starts, data fills in across the channels.
Illustration: Capture begin ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

1. End the data capture by clicking **Stop Capture**.
Illustration: Stop Capture button ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md)).

1. At the prompt, write the captured data to disk. Profiler stores it in a binary file with a `.drl` extension, reloads it from disk, and flips over to inspection mode.
**Note**
Skipping the save discards the data.
