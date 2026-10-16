# Using Math Nodes

<a id="source-using-math-nodes"></a> <a id="source-using-math-nodes-1"></a> <a id="source-rotation-math-2-node"></a> <a id="source-rotation-limit-node"></a> <a id="source-vector-decompose-nodes"></a> <a id="source-boolean-logic-node"></a> <a id="source-boolean-logic-node-attributes"></a>

Lumberyard's **Animation Editor** ships with a set of math nodes that run math operations on various kinds of input. Those math nodes pass the result(s) of the operation along as output.

**Topics**
+ Rotation Math 2 Node
+ Rotation Limit Node
+ Vector Decompose Nodes
+ Boolean Logic Node

### Rotation Math 2 Node

With the **Rotation Math 2** node, you can run math operations on incoming rotations, which take the form of [quaternions](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ly-glos-chap.md#quarternion).

This node multiplies the input rotation by the **Default Value** you set to express an output rotation. The **Default Value** stands in as the rotation for an unconnected input, and you supply it as Euler angle degrees — that is, rotation around the X, Y, and Z axes.

**To use the Rotation Math 2 node**

1. Run the **Output Rotation** output rotation output(s) into the input(s) of the **RotationMath2** node.

1. Pick the **RotationMath2** node.

1. Over in the right pane, on the **Attributes** tab, set the **Math Function**. The options are the following:.
**Rotate**
Multiplies two input quaternions, or one input with the **Default Value**.
**Inverse rotate**
Multiplies the **x** input by the inverse of the **y** input. You can also lean on this to work out X's rotation relative to Y.

1. If just one input rotation exists, set the unconnected rotation values (X, Y, Z) for the **Default Value**.

### Rotation Limit Node

With the **Rotation Limit** node, you can constrain an input rotation. To pull that off, the node breaks the quaternion's rotations apart along the relevant axes and confines their angles to a range. You set the minimum and maximum possible angle values to clear up any ambiguity between the shortest- or longest-path angle that two values describe.

**To use the **Rotation Limit** node**

1. Run a rotation output into the **Input Rotation** of the **RotationLimit** node.

1. Pick the **RotationLimit** node.

1. IIn the right pane, on the **Attributes** tab for **Rotation limits**, key in **Min angle** and **Max angle** values for **X**, **Y**, and **Z**.
**Note**
The **Min angle** can't go above the **Max angle**. Should it, the error shows up in red and the value won't commit to the graph.

1. For **Twist axis**, pick the **X**, **Y**, or **Z Axis**.

What the **Twist axis** names is the axis along which the **Rotation Limit** node decomposes the rotation and applies the constraints you've edited.

### Vector Decompose Nodes

With **Vector Decompose** nodes, you can emit one or more specific values out of a vector.

**Example**
Say you have a 3D vector XYZ marking a position in a 3D world, but a computation only needs its height (Z). You'd feed your vector into a **Vector3Decompose** node and use just the Z output for the calculation.

You can skip **Vector Decompose** nodes entirely when all you're doing is adding or subtracting a single X, Y, Z, or W position. For routine **Vector3**-to-**Vector2** (and the reverse) conversion, or **Vector3**-to-**Vector4** (and the reverse) conversion, the **Animation Editor** converts vectors automatically like so:
+ **Vector2** to **Vector3** – Adds the **Z** component set to `0`.
+ **Vector3** to **Vector2** – Ignores the **Z** component from **Vector3**.
+ **Vector3** to **Vector4** – Adds the **W** component set to `0`.
+ **Vector4** to **Vector3** – Ignores the **W** component from **Vector4**.

### Boolean Logic Node

With the **Boolean Logic** node, you can run a function across a pair of boolean inputs. A boolean always holds `1` or `0` — true or false — much like a check box. To the **Boolean Logic** node, anything non-zero reads as true (`1`) while zero reads as false (`0`). So `0.54`, `10.43`, and -`2.25` all register as true (`1`); only `0.0` registers as false (`0`).

For the output type, you can draw from the **Float** output or the **Bool** output. A `0` or `1` comes out of the **Bool** output, whereas the **Float** output emits a float value you set in the attributes.

### Boolean Logic Node Attributes

A set of attributes on the **Boolean Logic** node runs operations on boolean values.

****

| Attribute | Description |
| --- | --- |
| **Name** | Name of the node. |
| **Logic Function** | Lets you set the following functions against the boolean inputs: |
| **Default Value** | Stands in as a second value whenever only one input value is given. |
| **Float Result When True** | Sets a float value to emit when the boolean function comes out true (`1`). You also have to use the **Float** output connector to send this value out. |
| **Float Result When False** | Sets a float value to emit when the boolean function comes out false (`0`). You also have to use the **Float** output connector to send this value out. |
