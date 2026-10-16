# PhysX Collider: Collider component mode, Colliders as triggers

<a id="source-collider-component-mode"></a> <a id="source-colliders-as-triggers"></a>

Collider component mode is where you tune colliders using viewport manipulators. To enter it, head to the **Entity Inspector**, find the PhysX Collider component's properties, and click the **Edit** button sitting at their foot.

**Sub component modes**
Collider component mode offers three editing modes.
+ **Resize** mode scales the collider and works differently for each collider type.

Which manipulator shows up in the viewport during resize mode depends on the collider shape. Primitive colliders display their resize manipulator handles as black squares. **Physics Asset** colliders instead show the usual scale manipulator.
+ **Offset** mode shifts the collider relative to its entity transform.
+ **Rotation** mode spins the collider around the component's **Offset**.

**Resize (Sphere Shape)**
In **Sphere** resize mode, a single linear manipulator drives the **Radius** property.

Illustration: PhysX Collider component mode sphere resize manipulator ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-collider.md)).

**Resize (Box Shape)**
**Box** resize mode places six linear manipulators, one per face of the box. Acting together, they set the **Dimensions** property across its width, depth, and height.

Illustration: PhysX Collider component mode box resize manipulator ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-collider.md)).

**Resize (Capsule Shape)**
**Capsule** resize mode provides two linear manipulators. The top one drives the **Height** property; the side one drives the **Radius** property.

Illustration: PhysX Collider component mode capsule resize manipulator ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-collider.md)).

**Resize (Physics Asset Shape)**
**Physics Asset** resize mode supplies a three-axis scale manipulator.

Illustration: PhysX Collider component mode Physics Asset resize manipulator ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-collider.md)).

**Offset**
Offset mode supplies a three-axis translate manipulator.

Illustration: PhysX Collider component mode offset manipulator ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-collider.md)).

**Rotation**
Rotation mode supplies a three-axis rotate manipulator.

Illustration: PhysX Collider component mode rotate manipulator ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-collider.md)).

**Collider component mode hotkeys**
Collider component mode supports these navigation hotkeys.
+ **1** – Resize mode.
+ **2** – Offset mode.
+ **3** – Rotation mode.
+ **Control + Mouse Wheel Up** – Next mode.
+ **Control + Mouse Wheel Down** – Previous mode.
+ **R** – Reset current mode. Effectively an undo. Cycling through the Resize, Offset, and Rotation modes and pressing R reverts the changes made in whichever mode is current.
+ **Escape** – Exit component mode.

### Colliders as triggers

Triggers let colliders run efficient overlap tests. A collider tagged as a trigger has no forces applied when it intersects another collider. That comes in handy for noticing when something enters a region or when two objects overlap. Detect the overlap through Lua or Script Canvas.

**Note**
Since triggers skip contact resolution, you won't get the contact points between a trigger and another collider.
Triggers don't support triangle meshes.
You can't pair Trigger Area components with PhysX Collider.

Prerequisites: [owning PhysX Collider context](overview.md).
