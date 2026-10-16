# HMDDeviceRequestBus: IsInitialized

<a id="source-isinitialized"></a>

Reports whether the HMD has finished initializing. Initialization is complete once the HMD has fully connected to its required SDK and is ready for use.

**Syntax**

```
bool IsInitialized()
```

**Returns:** `true` if the device is initialized and usable; otherwise it returns `false`.

**Return Type:** `bool`

**Default Return:** `false`


Prerequisites: [owning HMDDeviceRequestBus context](get-tracking-state.md).
