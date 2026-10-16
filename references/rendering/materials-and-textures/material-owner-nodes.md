# Material Owner Nodes: Material Owner Nodes

<a id="source-material-owner-nodes"></a> <a id="source-material-owner-nodes-1"></a>

The **Script Canvas** editor gives you two avenues for working with materials. This section covers handling a material on one individual entity. Whenever you alter the entity that owns the material, that entity's material is cloned automatically, so your edits leave other entities sharing the same material untouched.

An entity counts as a *material owner* when it carries a component that supports materials. The **[Mesh](../mesh.md)** and **[Decal](decal/component-properties.md) ** components qualify; the **[Actor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-actor.md)** component does not yet.

You can also reach and change materials directly, which touches every entity the material is applied to. See [Material Nodes](material-nodes.md) for that.

**Important**
The material asset may not yet exist the first time the script activates (through `OnActivate` in Lua or the **On Graph Start** node in **Script Canvas**), depending on the material owner type. This can happen while assets are still loading. To work around it, use the **[On Ready](on-ready.md)** node rather than **On Graph Start**, or use the **[Is Ready](is-ready.md)** node.

**Topics**
+ [Get Material](get-material.md)
+ [Get Param Color](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-get-param-color-node.md)
+ [Get Param Number](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-get-param-number-node.md)
+ [Get Param Vector3](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-get-param-vector3-node.md)
+ [Get Param Vector4](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-get-param-vector4-node.md)
+ [Is Ready](is-ready.md)
+ [On Ready](on-ready.md)
+ [Set Material](set-material.md)
+ [Set Param Color](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-set-param-color.md)
+ [Set Param Number](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-set-param-number.md)
+ [Set Param Vector3](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-set-param-vector3.md)
+ [Set Param Vector4](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/material-owner-set-param-vector4.md)
