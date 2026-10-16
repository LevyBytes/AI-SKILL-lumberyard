# Material Variables

<a id="source-material-variables-set-input-color-set-input-number-set-input-string-"></a> <a id="source-overview"></a> <a id="source-material-variables"></a> <a id="source-material-variables-1"></a> <a id="source-get-material-variable-node"></a> <a id="source-inputs"></a> <a id="source-outputs"></a> <a id="source-set-material-variable-node"></a> <a id="source-inputs-1"></a> <a id="source-outputs-1"></a> <a id="source-material-variable-node-example"></a>

Nodes such as **Find by Name**, **Load by Name**, or **Clone** hand your script a material that stays valid for only a single frame; once that frame ends, the reference goes stale. To hold onto a material across frames so the rest of your script can keep using it, stash it inside a **Variable Material** node. This is also the node to reach for whenever you want to locate or load a material a single time as the game begins.

For details on building variable nodes, see Managing Script Canvas Variables.

**Note**
Before a material variable node does anything useful, you have to point its variable at a real material using a node like **Find by Name**, **Load by Name**, or **Clone**.

**Contents**
+ Get Material Variable Node
  + Inputs
  + Outputs
+ Set Material Variable Node
  + Inputs
  + Outputs
+ Material Variable Node Example

### Get Material Variable Node

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Material | Material | Sends the variable's current material. |

### Set Material Variable Node

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Material | Material | Sets the variable's current material. |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

### Material Variable Node Example

In the walkthrough below, a material variable node drives a material that pulses red.

1. Inside the **Variable Manager**, a variable material node called *MyMaterial* is declared.

1. A **Load by Name** node points at the `materials/gettingstartedmaterials/grid` material file, and a **Set MyMaterial** node captures that node's output into the variable.

1. At half-second intervals, the **Get MyMaterial** node feeds the variable into a **Set Param Color** node, cycling the material's **diffuse** parameter between red and white.

**Example**
Picture two entities: one carries the `primitive_cylinder.cfg` mesh and the other the `primitive_sphere.cfg` mesh, yet both reference the same `grid.mtl` material file. Running the Script Canvas graph recolors every entity that has that material assigned to it.
