# Setting Entity Targets: Setting Entity Targets

<a id="source-setting-entity-targets"></a> <a id="source-setting-entity-targets-1"></a>

Some nodes hold an entity property, which tells the node which entity it should act on. Out of the box, plenty of nodes point at **Self**, the entity whose **[Script Canvas](script-canvas.md)** component runs the current script. Nothing stops you from pointing at a different entity instead.

**To reference entities for a node**

1. Find the node you need in the **Node Palette** and drag it onto the canvas.

1. On the node, hover over the entity property and click the target icon.

1. From the Lumberyard Editor viewport or the **Entity Outliner**, pick the entity you want referenced.

1. To wipe the entity, hover over the entity property and click the **x** icon.

1. To send a property back to self, right-double-click the entity property and pick **Set to Self**.
