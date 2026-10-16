# PhysX Shape Collider: Colliders as triggers

<a id="source-colliders-as-triggers"></a>

Triggers let colliders run efficient overlap tests. A collider tagged as a trigger has no forces applied when it intersects another collider. That comes in handy for noticing when something enters a region or when two objects overlap. Detect the overlap through Lua or Script Canvas.

**Note**
Since triggers skip contact resolution, you won't get the contact points between a trigger and another collider.
Trigger Area components are legacy and can't be paired with PhysX Shape Collider.
