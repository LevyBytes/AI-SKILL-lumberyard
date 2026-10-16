# Collision Groups: Collision Groups, Example Collision Group Configuration

<a id="source-collision-groups"></a> <a id="source-collision-groups-1"></a> <a id="source-example-collision-group-configuration"></a>

Collision groups let you spell out which layers a collider interacts with. A collision group works much like a mask whose set bits each map to a collision layer.

A pair of colliders interacts when each one's collision layer sits in the other's collision group. If one collider's layer is absent from the other's collision group, the two don't interact.

**To create a collision group**

1. From Lumberyard Editor, open **Tools**, **PhysX Configuration**.

1. Click the **Collision Groups** tab. The layers set up on the **Layers** tab show here as columns.

1. Click **Add**, then type the group's name into the text box.

1. Check or clear the boxes to set which layers belong to each collision group.

1. Close the configuration tool. Changes to the groups only take effect once the configuration tool is closed.

**To assign a collision group to a collider**

1. Inside the Lumberyard Editor viewport, select whichever entity holds the collider.

1. Over in the **Entity Inspector**, within the **PhysX Collider** component, at **Collides With**, choose one of your created collision groups from the drop-down list.

### Example Collision Group Configuration

The example below sets up **Player**, **Enemy**, **Bullet**, **Foliage**, and **Terrain** layers, along with these collision groups:
+ **PlayerBullet** – Collides with **Enemy** and **Terrain**.
+ **EnemyBullet** – Collides with **Player** and **Terrain**.
+ **TerrainCollision** – Collides with **Player**, **Enemy**, **Bullet**, and **Terrain**.
+ **PlayerCollision** – Collides with **Enemy**, **Bullet**, and **Terrain**.

A bullet the player fires carries this layer and group:
+ Layer: **Bullet**
+ Group: **PlayerBullet**

A bullet the enemy fires carries this layer and group:
+ Layer: **Bullet**
+ Group: **EnemyBullet**

**Note**
There's no need to define an "enemy bullet" or "player bullet" layer. Instead you keep a single **Bullet** layer and build separate collision groups to spell out what it collides with.
