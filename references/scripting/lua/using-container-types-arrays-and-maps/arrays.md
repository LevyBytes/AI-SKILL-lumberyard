# Using Container Types \(Arrays and Maps\)

<a id="source-using-container-types-arrays-and-maps"></a> <a id="source-using-container-types-arrays-and-maps-1"></a> <a id="source-arrays"></a> <a id="source-array-pin-icons"></a> <a id="source-array-operation-nodes"></a> <a id="source-automatic-data-pin-typing"></a> <a id="source-chaining-array-operation-nodes"></a>

Both arrays and maps are supported in Script Canvas.

### Arrays

An array reserves a dynamic, contiguous block of memory able to store values of a single type.

**To create an array variable**

1. In the **Variable Manager**, do one of the following:
   + Click **Create Variable**, then click **Array**.

or
   + In the **Variable Type** search box, type **Array**, then click **Array**.
Illustration: Creating an array variable in Script Canvas. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-containers.md)).

1. Fill in the details for your array, then click **Create**.
Illustration: Enter information to create your array. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-containers.md)).
   + For **Variable Name**, type the name of your array variable.
   + For **Container Type**, use **Array**.
   + For **Type**, pick the data type the array will hold.
   + (Optional) Selecting **Pin To Variable List** keeps the array handy at the top of the **Variable Manager** variable list. After that, clicking **Create Variable** shows the array there as **Array<*data_type*>** — convenient when the same type comes up again and again.
Illustration: Array variable pinned to the variable list in Variable Manager. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-containers.md)).

### Array Pin Icons

A handful of nodes — **OnEntitiesSpawned** or **Get String Array**, for instance — hand back their data as arrays. On those nodes, the array data pins carry a square icon, and its color tells you the array's data type.

Illustration: Array data pins color-coded by data type. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-containers.md)).

### Array Operation Nodes

Within the **Node Palette**, the **Containers** section collects nodes for adding, fetching, and removing array elements.

Illustration: Container node operations. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-containers.md)).
+ **Add Element at End** – Appends an element to the back of the container.
+ **Clear All Elements** – Empties the container of every element.
+ **Erase** – Deletes whatever element sits at the given index or key.
+ **For Each** – Walks through every element of a container in turn.
+ **Get Element** – Hands back the element at the given index or key.
+ **Get First Element** – Hands back the container's first element.
+ **Get Last Element** – Hands back the container's last element.
+ **Get Size** – Reports how many elements the container holds.
+ **Insert** – Places an element into the container at the given index or key.
+ **Is Empty** – Reports whether the container has no elements.

Every container operation node carries an **In** pin and a **Source** pin.

All of them also expose an **Out** pin, with **For Each** as the exception: it instead fires an **Each** pin once per element in the container. **For Each** additionally provides a **Break** pin and a **Finished** pin. Signalling **Break** halts the loop. **Finished** fires either when every element has been visited or when **Break** has cut the iteration short.

Illustration: For Each node connection pins. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-containers.md)).

#### Automatic Data Pin Typing

Pins on container operations adapt to context. A data input or output pin simply inherits the type of whatever pin it gets wired to.

**Example**
Below, the array holds the `string` type.

Illustration: Connecting a Get container node to a container operation node. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-containers.md)).
Wiring the **Array&lt;String&gt;** pin into the **Source** pin of the **Add Element at End** node triggers these automatic adjustments:
+ The **Source** pin becomes the `string` type.
+ The **Add Element at End** node grows to add a **String** text box for entering a string value.
+ The pin icon and connecting lines recolor to match the data type in play — blue, in this example.
+ A **Container** pin shows up on the target node so output can be chained.

Illustration: Example of automatic data pin typing. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-containers.md)).

#### Chaining Array Operation Nodes

Most array operation nodes expose a **Container** output pin, which lets you string multiple operations together on one array, as the next image shows.

Illustration: Chained array operation nodes. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-containers.md)).
