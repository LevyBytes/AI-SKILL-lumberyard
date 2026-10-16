# Creating A Custom Asset Builder: 4. (Optional) Implement Message Logging, Logging Resources

<a id="source-4-optional-implement-message-logging"></a> <a id="source-logging-resources"></a>

When you want to log builder registration from your lifecycle component, use this syntax:

```
BuilderLog(AZ::Uuid builderId, const char* message, ...)
```

`BuilderLog` writes messages at the application level. For logging messages specific to a job from inside the builder classes, fall back on the standard `AZ_Trace` macros — like these — within your builder class's function callbacks:

```
AZ_TracePrintf(window, msg) 
AZ_Warning(...) 
AZ_Error(...) 
AZ_Assert(...)
```

That way your messages end up in the job's log file and surface in Asset Processor's log view for that particular job.

### Logging Resources

To get the `BuilderLog` source code, see `lumberyard_version\dev\Code\Tools\AssetProcessor\AssetBuilderSDK\AssetBuilderSDK\AssetBuilderSDK.*`.

For the trace-related source code, see `lumberyard_version\dev\Code\Framework\AzCore\AzCore\Debug\Trace.*`.

Prerequisites: [owning Creating A Custom Asset Builder context](builder-resources.md).
