# Environment Nodes: Environment Nodes

<a id="source-environment-nodes"></a> <a id="source-environment-nodes-1"></a>

Within **Script Canvas**, environment nodes let you set up sky elements — sun position, moon position, the skybox material, and so on — giving you fine-grained control over each one individually.

A few environment nodes (**[Set Sun Latitude](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-sun-latitude-node.md)**, for one) carry a **Force Update** parameter that's useful when you want an abrupt shift in how the sky looks. Normally time advances slowly and the sky changes only gradually, so to save performance Lumberyard refreshes just a slice of the sky each frame. Players rarely catch that optimization while the sky drifts gently. A sudden, large change is a different story — players may spot odd artifacts. Setting **Force Update** to `True` sidesteps this by redrawing the whole sky in one frame.

For high-level, automatic control over how the sky's appearance updates, lean on the time of day system. See [Adding Sky Effects](../../environment/sky-and-weather/adding-sky-effects.md) and [Time of Day Nodes](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-time-of-day-nodes.md) for more.

**Topics**
+ [Get Moon Latitude](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-moon-latitude-node.md)
+ [Get Moon Longitude](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-moon-longitude-node.md)
+ [Get Sun Latitude](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-sun-latitude-node.md)
+ [Get Sun Longitude](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-sun-longitude-node.md)
+ [Get Wind Direction](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-wind-direction-node.md)
+ [Set Moon Latitude](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-moon-latitude-node.md)
+ [Set Moon Longitude](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-moon-longitude-node.md)
+ [Set Skybox Angle](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-sky-box-angle.md)
+ [Set Skybox Material](../../rendering/materials-and-textures/set-skybox-material.md)
+ [Set Skybox Stretch](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-sky-box-stretch.md)
+ [Set Sun Latitude](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-sun-latitude-node.md)
+ [Set Sun Longitude](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-sun-longitude-node.md)
+ [Set Wind Direction](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-wind-direction-node.md)
