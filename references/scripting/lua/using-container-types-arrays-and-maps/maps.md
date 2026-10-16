# Using Container Types \(Arrays and Maps\): Maps, Map Pin Icons, Map Operation Nodes, Data Pin Typing, and Chaining

<a id="source-maps"></a> <a id="source-map-pin-icons"></a> <a id="source-map-operation-nodes-data-pin-typing-and-chaining"></a>

A map stores key-value pairs. In the **Variable Manager**, a map is marked by a small split rectangular icon.

Illustration: A map variable in the Script Canvas Variable Manager. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-containers.md)).

**To create a map variable**

1. In the **Variable Manager**, do one of the following:
   + Click **Create Variable**, then click **Map**.

or
   + In the **Variable Type** search box, type **Map**, then click **Map**.
Illustration: Creating a map variable in Script Canvas. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-containers.md)).

1. Fill in the details for your map, then click **Create**.
Illustration: Enter information to create a key-value pair map. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-containers.md)).
   + For **Variable Name**, type the name of your map variable.
   + For **Container Type**, use **Map**.
   + For **Key**, pick a data type for the key.
   + For **Value**, pick a data type for the value.
   + (Optional) Selecting **Pin To Variable List** keeps the map handy in the **Variable Manager** variable list. After that, clicking **Create Variable** lists the map as **Map<*key_data_type*,*value_data_type*>** — convenient when you reuse the same key-pair combination often.
Illustration: A map variable pinned to the variable list in the Variable Manager. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-containers.md)).

### Map Pin Icons

Reach for **Get** or **Set** nodes to read values out of a map or change it. A map's data pins use square icons painted in two colors — one for the key's data type, the other for the value's.

Illustration: Dual-color map data pin icons. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-containers.md)).

### Map Operation Nodes, Data Pin Typing, and Chaining

Maps share the very same container operation nodes that arrays use. Just like with arrays, the data pins pick up the data types of whichever map they connect to, as the following image shows.

Illustration: Container operations for maps. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-containers.md)).

And as with arrays, a map offers a data output pin for chaining several operations on the same map.

Illustration: Chained map operations. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-containers.md)).


Prerequisites: [owning command, object or section context](arrays.md).
