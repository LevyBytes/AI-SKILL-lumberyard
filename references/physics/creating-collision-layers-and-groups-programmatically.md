# Creating Collision Layers and Groups Programmatically

<a id="source-creating-collision-layers-and-groups-programmatically"></a> <a id="source-creating-collision-layers-and-groups-programmatically-1"></a> <a id="source-retrieving-layers-and-groups"></a> <a id="source-creating-collision-groups-in-code"></a>

The collision layers and groups API lives in the `Collision.h` and `CollisionBus.h` headers. The example include statements below show how to pull them in.

```
// Main API
#include <AzFramework/Physics/Collision.h>

// Bus API
#include <AzFramework/Physics/CollisionBus.h> 

// For the rest of the examples:
using namespace AzFramework;
using namespace Physics;
```

For the source code, see the `lumberyard_version\dev\Code\Framework\AzFramework\AzFramework\Physics\Collision.*` files.

### Retrieving Layers and Groups

The `layer(`*layer_name*`)` and `group(`*group_name*`)` methods let you fetch instances of collision layers and groups that you set up in Lumberyard Editor. They look up the definitions made in the **PhysX Configuration** tool. When no collision layer matches the name, the default layer (`0`) comes back.

```
CollisionLayer layer("MyLayer");
CollisionGroup group("MyGroup");
```

A bus also works for looking up layers and groups, as shown here:

```
CollisionLayer layer;
CollisionRequestBus::BroadcastResult(layer, &Physics::CollisionRequests::GetCollisionLayerByName, layerName);
CollisionGroup group;
CollisionRequestBus::BroadcastResult(group, &Physics::CollisionRequests::GetCollisionGroupByName, groupName);
```

### Creating Collision Groups in Code

Beyond the predefined collision groups you build in Lumberyard Editor, code lets you create collision groups at runtime. That comes in handy when the layers involved aren't known ahead of time and so the group has to be defined while the game runs.

The example below builds a collision group at runtime holding an `Enemy` layer and a `Tree` layer. It covers the case where which tree and which enemy are involved isn't known before gameplay begins.

```
CollisionLayer layer1("Enemy"), layer2("Tree");
CollisionGroup group = AzFramework::Physics::CollisionGroup::None;
group.SetLayer(layer1, true);
group.SetLayer(layer2, true);
```

When every layer needed to assemble the collision group is on hand at once, overloaded operators work too, as in this example:

```
CollisionGroup group = CollisionLayer("Layer1") | CollisionLayer("Layer2") | CollisionLayer("Layer3");
```
