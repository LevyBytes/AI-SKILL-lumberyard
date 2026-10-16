# Audio Preload: Audio Preload, Audio Preload Properties, EBus Request Bus Interface

<a id="source-audio-preload"></a> <a id="source-audio-preload-1"></a> <a id="source-audio-preload-properties"></a> <a id="source-ebus-request-bus-interface-2"></a>

With the **Audio Preload** component, you can load and unload ATL preloads, which hold references to soundbanks. The loading type can be set to automatic or manual. Under the automatic type, preloads load when the component activates and unload when it deactivates. Under the manual type, the component sits idle until the user issues a request.

### Audio Preload Properties

The **Audio Preload** component has the following properties:

**Preload Name**
The default ATL Preload that this component loads or unloads, by name. Change this property to set a custom default ATL preload.
Default: Blank

**Load Type**
Set to **Auto** or **Manual**.
Under **Auto**, preloads load when the component activates and unload when it deactivates.
Under **Manual**, preloads load and unload only when the user requests it through the interface.
Default: Auto

### EBus Request Bus Interface

Use the following request functions with the EBus interface to communicate with other components of your game.

For more information about using the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](../components/ebus/working-with-the-event-bus-ebus-system.md).

**Load**

| --- |--- |
| Name | Load |
| Description | Loads the default ATL preload (if it is set) |
| Parameters | None |
| Return | None |
| Scriptable | Yes |

**Load**

| --- |--- |
| Name | Unload |
| Description | Unloads the default ATL preload (if it is set) |
| Parameters | None |
| Return | None |
| Scriptable | Yes |

**Load**

| --- |--- |
| Name | LoadPreload |
| Description | Loads an ATL preload by name |
| Parameters |  **preloadName**  Name of an ATL Preload to load  |
| Return | None |
| Scriptable | Yes |

**Load**

| --- |--- |
| Name | UnloadPreload |
| Description | Unloads an ATL preload by name |
| Parameters |  **preloadName**  Name of an ATL Preload to unload  |
| Return | None |
| Scriptable | Yes |

**Load**

| --- |--- |
| Name | IsLoaded |
| Description | Returns whether this component has loaded an ATL preload |
| Parameters |  **preloadName**  Name of an ATL Preload to check  |
| Return | bool True if this component has already loaded the specified preload, false otherwise |
| Scriptable | Yes |
