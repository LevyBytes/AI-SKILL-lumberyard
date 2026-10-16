# Register a Python Asset Builder: Register a Python Asset Builder

<a id="source-register-a-python-asset-builder"></a> <a id="source-register-a-python-asset-builder-1"></a>

For an asset builder, a Python Asset Builder script has to register both a file pattern and a unique builder ID. Describe the builder itself through `azlmbr.asset.builder.AssetBuilderDesc`, and tie the script into the asset building process with `azlmbr.asset.builder.PythonAssetBuilderRequestBus`. Registration can key off a file-extension pattern like `*.myasset`, or off a folder-and-file regular expression such as `^[a-zA-Z]:\\MyAssets[\\\S|*\S]?.*$)`.

After the Python Asset Builder registers cleanly, a handler tied to its builder ID fields the asset builder events for creating and processing jobs. To wire up those callbacks, the script instantiates a `azlmbr.asset.builder.PythonBuilderNotificationBusHandler` at module scope.

**Contents**
+ [PythonAssetBuilderRequestBus](python-asset-builder-request-bus/asset-builder-pattern.md)
+ [AssetBuilderPattern](python-asset-builder-request-bus/asset-builder-pattern.md)
+ [AssetBuilderDesc](python-asset-builder-request-bus/asset-builder-pattern.md)
+ [PythonBuilderNotificationBusHandler](python-asset-builder-request-bus/python-builder-notification-bus-handler.md)
+ [Example: Register an asset builder](python-asset-builder-request-bus/python-builder-notification-bus-handler.md)
