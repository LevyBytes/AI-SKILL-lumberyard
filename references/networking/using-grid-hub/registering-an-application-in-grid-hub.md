# Using GridHub

<a id="source-using-gridhub-using-group-selections-and-reference-spaces-step-5-handle-selection-in-the-viewport-get-enabled-"></a> <a id="source-overview"></a> <a id="source-using-gridhub"></a> <a id="source-using-gridhub-1"></a> <a id="source-registering-an-application-in-gridhub"></a>

****
GridHub is in preview release and is subject to change.

For debugging purposes, Lumberyard provides GridHub as a connection hub. It serves as a single point through which the local clients you designate link up and trade information. Launching Lumberyard's diagnostic and debugging tools `Profiler.exe` or `LuaIDE.exe` (found in the `\dev\Bin64` directory) kicks off GridHub as a Windows background process, which is what makes those tools work. For more on Profiler, see [Profiler](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-intro.md).

**Note**
Since GridHub watches for connections on the loopback address (`127.0.0.1`), it has to run on the very same machine as the target application.

**Topics**
+ [Registering an Application in GridHub](registering-an-application-in-grid-hub.md)
+ [Viewing and Configuring GridHub](viewing-and-configuring-grid-hub.md)
+ [Troubleshooting GridHub](viewing-and-configuring-grid-hub.md)

### Registering an Application in GridHub

So that Profiler can pull information from an application, register it in GridHub by adding `AzFramework::TargetManagementComponent` to that application's `SystemComponent`.

**Note**
 Lumberyard's built-in applications come with this component already in place.
