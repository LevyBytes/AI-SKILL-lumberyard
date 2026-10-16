# Using EBus Request Bus Interface for Virtual Reality: Using EBus Request Bus Interface for Virtual Reality, IsRenderingToHMD

<a id="source-using-ebus-request-bus-interface-for-virtual-reality"></a> <a id="source-using-ebus-request-bus-interface-for-virtual-reality-1"></a> <a id="source-isrenderingtohmd"></a>

To talk to other components in your game, call the request function below over the StereoRendererBus event bus (EBus) interface.

For more information about using the EBus interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

### IsRenderingToHMD

Returns true when the renderer is drawing to the HMD.

**Parameters**
None

**Response**
`True` or `False`

**Scriptable**
Yes
