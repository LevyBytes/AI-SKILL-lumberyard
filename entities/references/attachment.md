# Attachment, Behavior Tree, Camera, Camera Rig ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Attachment; Behavior Tree; Camera; Camera Rig; Comment; Entity Inspector; Customizing the Entity Icon; Pinning an Entity's Inspector; Setting an Entity Status; Entity Outliner; Working with Entities.

## Attachment

### Attachment

The **Attachment** component lets one entity bind itself to a bone on another entity's skeleton.

### Attachment Component Properties

The **Attachment** component has the following properties.

****

| Name | Description |
| --- | --- |
| Target entity | Names the character entity you want to attach to. |
| Joint name | Names the joint you want to attach to the entity. |
| Position offset | The x, y, and z local position offset measured from the target bone. |
| Rotation offset | The x, y, and z local rotation offset measured from the target bone. |
| **Scale offset** | The x, y, and z local scale offset measured from the target bone. |
| Attached initially | Whether to bind to the target entity automatically. |
| **Scaling** | How the object's scaling is worked out. You can specify the following values: [[See the AWS documentation website for more details]] |

### EBus Request Bus Interface

Use the following request functions with the event bus (EBus) interface to communicate with other components of your game.

For more information, see [Working with the Event Bus (EBus) system](ebus-intro.md).

****

| Function Name | Description | Parameters | Scriptable |
| --- | --- | --- | --- |
| Attach | Switches an entity's attachment target. The entity breaks away from whatever target it had before. | `targetEntityId` – ID of the entity in which to attach. `targetBoneName` – Name of bone in which to attach the entity. If a bone is not found, then attach to target entity's transform origin. `offsetTransform` – Attachment's offset from target. | Yes |
| Detach | Releases the target from the entity. | None | Yes |
| SetAttachmentOffset | Refreshes the entity's offset from the target. | offsetTransform – Attachment's offset from target. | Yes |

### EBus Notification Bus Interface

Use the following notification functions with the EBus interface to communicate with other components of your game.

For more information, see [Working with the Event Bus (EBus) system](ebus-intro.md).

****

| Function Name | Description | Parameters | Scriptable |
| --- | --- | --- | --- |
| OnAttached | Signals that the entity has bound itself to the target. | targetEntityId – ID of the target in which is being attached. | Yes |
| OnDetached | Signals that the entity is releasing from its target. | `targetEntityId` – ID of the target in which is being detached. | Yes |

## Behavior Tree

### Behavior Tree

The **Behavior Tree** component loads and runs a behavior tree for the entity it's attached to.

### Behavior Tree Component Properties

The **Behavior Tree** component has the following properties:

**Behavior tree asset**
Pick an `XML` file that holds a behavior tree definition.

**Enabled initially**
When ticked, the behavior tree loads and activates together with the entity.

### EBus Request Bus Interface

Use the following request functions with the event bus (EBus) interface, `BehaviorTreeComponentRequestBus`, to communicate with other components of your game.

For more information about using the EBus interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### StartBehaviorTree

Starts an inactive behavior tree associated with this entity.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### StopBehaviorTree

Stops an active behavior tree associated with this entity.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### GetVariableNameCrcs

Gets a list of all `crc32s` of the variable names.

**Parameters**
None

**Return**
`AZStd::vector<AZ::Crc32>`

**Scriptable**
Yes

### GetVariableValue

Gets the value associated with a variable.

**Parameters**
`AZ::Crc32 variableNameCrc`

**Return**
`bool`

**Scriptable**
Yes

### SetVariableValue

Sets the value associated with a variable.

**Parameters**
`AZ::Crc32 variableNameCrc`
bool `newValue`

**Return**
None

**Scriptable**
Yes

The following is an example of script using the **Request Bus Interface**.

```
local behaviortreescript =
{
    Properties =
    {
        Target = EntityId(),
    },
}

function behaviortreescript:OnActivate()
    BehaviorTreeComponentRequestBus.Event.StartBehaviorTree(self.entityId)
    BehaviorTreeComponentRequestBus.Event.SetVariableValue(self.entityId, Crc32("HasTarget"), self.Properties.Target:IsValid())
end

return behaviortreescript
```

## Camera

### Camera

The **Camera** component lets an entity serve as a camera. Before you can use it, your project needs a Camera Framework gem. For information, see [Camera Framework Gem](gems-system-gem-camera.md).

### Camera Component Properties

The **Camera** component has the following properties:

****

| Name | Description |
| --- | --- |
| **Field of view** | Vertical field of view in degrees. Valid values: `0` to `180`  Default value: `75` |
| **Near clip distance** | Distance to the near clip plane of the view frustum in meters. Default value: `0.2` |
| **Far clip distance** | Distance to the near far plane of the view frustum in meters. Default value: `1024` |
| **Be this camera** | The editor adopts the chosen camera as its own view. For more information, see [Changing the Camera View](lumberyard-editor-viewport.md#lumberyard-editor-viewport-camera). |
| Frustum length | Length of the frustum shape. Default value: `1.0` percent |
| **Frustum color** | Color of the frustum shape. Default value: `255`, `255`, `0` |

### EBus Request Bus Interface

Use the following request functions with the event bus (EBus) interface, `CameraRequestBus`, to communicate with other components of your game.

For more information, see [Working with the Event Bus (EBus) system](ebus-intro.md).

****

| Request Name | Description |
| --- | --- |
| `GetFov` | Gets the current field of view. |
| `SetFov` | Sets the current field of view. |
| `GetNearClipDistance` | Gets the current near clip distance. |
| `SetNearClipDistance` | Sets the current near clip distance. |
| `GetFarClipDistance` | Gets the current far clip distance. |
| `SetFarClipDistance` | Sets the current far clip distance. |

The following is an example of script using the **Request Bus Interface**.

```
local camerasample =
{
    Properties =
    {
    }
}

function camerasample:OnActivate()
    CameraRequestBus.Event.SetFov(self.entityId, 85)
    local nearClip = CameraRequestBus.Event.GetNearClipDistance(self.entityId)
    CameraRequestBus.Event.SetFarClipDistance(self.entityId, nearClip + 1024)
end

return camerasample
```

### Creating Camera Entity from View

To make a static camera view from a particular entity, right-click that entity in the viewport and choose **Create camera entity from view**. Lumberyard drops a new entity carrying a camera component at the same spot. Tweak the camera's view by editing its transform component.

## Camera Rig

### Camera Rig

The **Camera Rig** component lets you add and strip behaviors that drive your camera entity. Before you can use the camera component, your project needs the [Camera Framework Gem](gems-system-gem-camera.md).

### Camera Rig Component Properties

The **Camera Rig** component has the following properties:

[ **Target acquirers**](#target-acquirers)
A set of behaviors describing how a camera picks a target. The rig works through each acquirer in listed order until one lands a target.

[ **Look-at behaviors**](#look-at-behaviors)
A set of behaviors that adjust the look-at target transform. The rig runs them in order to arrive at a final target transform.

[ **Transform behaviors**](#transform-behaviors)
A set of behaviors that adjust the camera transform off the look-at target transform. The rig runs them in order before it sets the camera component's transform.

### Target Acquirers

**Target Acquirers** spot valid targets and grab their transforms for the rest of the rig behaviors to use.

### Acquire By Tag

**AcquireByTag** has the following properties:

**Target tag**
Locate a target by its tag. When several entities turn up, the first to answer wins.

**Use Target Rotation**
When ticked, factors the target's rotation into how the camera behaves.

**Use Target Position**
When ticked, factors the target's position into how the camera behaves.

### Acquire By Entity Id

**AcquireByEntityId** has the following properties:

**Entity Target**
Pick a specific entity to serve as the camera target

**Use Target Rotation**
When ticked, factors the target's rotation into how the camera behaves.

**Use Target Position**
When ticked, factors the target's position into how the camera behaves.

### Look-at Behaviors

**Look-at Behaviors** alter the target transform so as to shape camera behavior.

### OffsetPosition

Reach for **OffsetPosition** when you want to shift the target transform's position. A position often comes off the base of a model. Say, though, that you'd rather fix it 1.8 meters up from that base; this property gives you that positional offset.

**Look-at Behaviors** has the following properties:

**Positional Offset**
Vector displacement of the target transform's position.

**Offset Is Relative**
When ticked, uses local coordinates. When unticked, uses world-basis vectors for the offset.

### Rotate Camera Target

Reach for **Rotate Camera Target** to turn the target independently of its source target. A common use is letting a character glance upward and downward while the body stays unpitched.

**Rotate Camera Target** has the following properties:

**Axis of Rotation**
The target cardinal axis the camera rotates around. Pick the **X**, **Y**, or **Z** axis.

**Event Name**
Name of the event supplying the rotation values.

**Invert Axis**
When ticked, flips the axis of rotation.

**Rotation Speed Scale**
Multiplier applied to incoming input values to scale how fast the rotation goes.

### SlideAlongAxisBasedOnAngle

Reach for **SlideAlongAxisBasedOnAngle** to move the look-at target's position according to an angle. Imagine, say, configuring the target to glide along the forward/backward axis according to pitch. When it pitches downward, the position moves out in front of the target. Where the target rides on the character, looking down lands it ahead of the character while looking up sends it behind.

**SlideAlongAxisBasedOnAngle** has the following properties:

**Axis to slide along**
Pick an axis for the target to slide along:
+ **Forwards and Backwards**
+ **Right and Left**
+ **Up and Down**

**Angle Type**
Pick the angle type the slide keys off:
+ **Pitch**
+ **Yaw**
+ **Roll**

**Vector Component to Ignore**
Pick a vector component to skip: **None**, **X**, **Y**, or **Z**.

**Max Positive Slide Distance**
The farthest slide along the axis once the angle hits 90 degrees.

**Max Negative Slide Distance**
The farthest slide along the axis once the angle hits -90 degrees.

### Transform Behaviors

**Transform Behaviors** are central to how the camera answers the target. You can, for instance, have the camera face the target, trail it from a distance, or trail it at a set angle.

### FaceTarget

**FaceTarget** turns the camera's transform rotation so it looks at the target. Just add it to use it; there's nothing else to configure.

### FollowTargetFromAngle

**FollowTargetFromAngle** has the camera trail the target from an angle you set. It suits top-down, isometric, and side-scrolling cameras well.

**Follow Target from Angle** has the following properties:

**Angle**
Angle at which to follow the target.

**Rotation Type**
Rotation type of the angle for following the target: yaw, pitch, or roll.

**Distance from Target**
The distance in meters from which the camera follows the target.

### FollowTargetFromDistance

**FollowTargetFromDistance** has the camera trail the target from a distance you set. You can also bind named events that make the camera zoom in toward or out from a target.

**FollowTargetFromDistance** has the following properties:

**Follow Distance**
The distance in meters from which the camera follows the target.

**Minimum Follow Distance**
Minimum distance from which the camera follows the target.

**Maximum Follow Distance**
Maximum distance from which the camera follows the target.

**Zoom In Event Name**
Event name that shrinks the current follow distance, effectively zooming in.

**Zoom Out Event Name**
Event name that grows the current follow distance, effectively zooming out.

**Zoom Speed Scale**
Scale amount for the incoming zoom value.

**Player Index**
The index of the player (device index) that this feature supports.

### Offset Position

**Offset Position** places the camera at the target's position plus an offset.

**Offset Position** has the following properties:

**Offset**
The vector offset in meters from the target.

**Is Offset Relative**
When ticked, local basis vectors are used. When unticked, world-basis vectors are used.

### Rotate

Reach for **Rotate** to spin a camera about one of its axes (**X**, **Y**, or **Z**).

**Rotate** has the following properties:

**Angle**
Angle in degrees to rotate the camera.

**Axis**
Axis about which to rotate the camera.

## Comment

### Comment

With the **Comment** component you can attach long-form text notes to component entities. Once enabled, the **Comment** component opens a dialog box that grows to fit however much text you type. The comment text box earns its keep in cases like these:
+ Spell out the way an entity's scripts or components work together with the others
+ Lay out how the various parts of a level connect
+ Pass along notes, directions, or descriptions for your teammates

### Comment Properties

A single property belongs to the **Comment** component:

**Comment text box**
Holds the comment text you write for the component entity.
Default: None

### Using the Comment Component

To take advantage of this feature, drop the component onto an entity somewhere in your level.

**To use the Comment component**

1. From Lumberyard Editor, right-click your level's viewport and pick **Create entity**.

1. Over in the **Entity Inspector**, click **Add Component**.

1. Under **Editor**, click **Comment**.

1. Back in the **Entity Inspector**, under **Comment**, type your comments for the component entity into the text box.

## Entity Inspector

### Entity Inspector

Every component on every entity is managed through the **Entity Inspector**. Pick an entity in the **Entity Outliner** or the viewport and its attached components show up in the **Entity Inspector**.

**To open the Entity Inspector**

1. From Lumberyard Editor, choose **Tools**, **Entity Inspector**.

1. In the viewport or the **Entity Outliner**, select an entity.

1. The **Entity Inspector** then surfaces the following:
   + **Name** – The entity's name. You're free to type a different one.
   + **Entity Icon** – A customizable icon that makes the entity easy to spot in the viewport.
   + **Status** – The entity's active state. At level start the entity can run active, sit inactive, or be active in editor mode only.
   + **Entity ID** – Whenever this entity ID turns up in a message, error, or assert, you can track the entity down by searching for the ID in the **Entity Outliner**.
   + The entity's attached components are listed below.

Put the **Entity Inspector** to work for the following:
+ Add components to entities
+ Modify component properties
+ Remove, copy, cut, and paste components
+ Set the entity status
+ Customize the entity icon
+ Pin an entity's inspector
+ Create your own help topic for your custom component

**Note**
For the full list of available components and what they do, see Component Reference. Each component header also carries a **Help** icon you can click to open that component's help topic.

## Customizing the Entity Icon

### Customizing the Entity Icon

An entity with no components attached starts out with the **Transform** component's icon as its default. As soon as you attach another component, the icon switches to whichever component you added first to that entity.

You're also free to set an icon of your own.

**To customize an entity icon**

1. In the **Entity Inspector**, click the icon image up at the top.

1. Choose **Set custom icon**.

1. Pick an icon out of your game project directory.

## Pinning an Entity's Inspector

### Pinning an Entity's Inspector

Pinning an entity's inspector keeps it open and on screen even after you click a different entity. You can pin inspectors for several entities and even open multiple pinned instances of the same entity, which makes it easy to compare entities and their components side by side.

A pinned inspector behaves like this:
+ Keeps displaying its pinned entity no matter which other entity you click.
+ Works the same as the main **Entity Inspector** window.
+ Shuts when you load a different level or leave Lumberyard.
+ Convert a loose entity into a slice and the pinned inspector follows over to the matching new slice entity.
+ Survives the trip into and back out of game mode.
+ Editing a given entity refreshes every pinned inspector tied to it.

A pinned inspector can be opened from either the **Entity Outliner** or the **Entity Inspector**.

**To pin an inspector**

1. Select an entity.

1. Do one of the following:

1. In the **Entity Outliner**, right-click the entity and then choose **Open pinned Inspector**.

1. In the **Entity Inspector**, click the pin icon.

1. Over in Lumberyard Editor, your pinned entity inspectors are now visible.
**Example**

## Setting an Entity Status

### Setting an Entity Status

Out of the box, an entity comes up active in a level. While building a game, you can instead have an entity stay inactive until something — a script, a player action, or similar — switches it on. There's also an editor-only setting, handy when you want an entity disabled during gameplay or you're making test entities or visual notes for whoever is working in your game.

**To set an entity's status**

1. From the **Entity Outliner** or the viewport, select an entity.

1. In the **Entity Inspector**, open the **Status** drop-down menu and pick one of these:
   + **Start active** – the entity runs from the moment the level loads.
   + **Start inactive** – the entity sits idle as the level loads.
   + **Editor only** – the entity comes alive solely in editor mode.

1. After you mark an entity **Start Inactive** or **Editor only**, select it to read its status in the **Entity Outliner** and the viewport.
**Example Start Inactive**

An inactive entity carries a strikethrough icon, and inactive text shows up in the viewport.
**Example Editor only**

An editor-only entity has an unshaded icon, and editor-only text shows up in the viewport.

## Entity Outliner

### Entity Outliner

Every entity and slice in the level is listed in the **Entity Outliner**. From here you can inspect parenting hierarchies, lock down selections, toggle entity visibility in the viewport, and set up search filters.

**To open the Entity Outliner**

1. From Lumberyard Editor, choose **Tools**, **Entity Outliner**.

1. Inside the **Entity Outliner** you can create, select, search, and filter entities.

To grab more than one entity at a time in the **Entity Outliner**, use either of these:
   + Hold **CTRL** and **Left Mouse Click** to add entities to a multi-selection one by one.
   + Hold **Shift** and **Left Mouse Click** to grab a whole range of entities at once.

**Note**
White entities are freestanding entities.
Blue entities belong to a slice. The slice icons section has more on this.

## Working with Entities

### Working with Entities

**Topics**
+ Creating an Entity
+ Reordering Entities
+ Hiding and Showing Entities
+ Locking Entities
+ Search and Filter for Entities

### Reordering Entities

Newly created entities and freshly instantiated slices land at the bottom of the **Entity Outliner** list.

**To reorder entities in the Entity Outliner**

1. To shift an entity, right-click it and choose **Move up** or **Move down**.

1. Dragging works too: select one or more entities and drag them where you want, releasing once a white line marks your target spot.

1. To make one entity a child of another, drag it onto the entity meant to be its parent. A white box outlines the parent entity.

### Hiding and Showing Entities

Hiding entities keeps them out of the viewport so only the ones you care about remain visible. Hide a parent and all of its children hide along with it. You can also hide individual child entities inside a parent.

**To hide and show entities**

1. In the **Entity Outliner**, click the eye icon beside the entity. A crossed-out eye means that entity is no longer drawn in the viewport.

1. Click the icon a second time to bring the entity back.

### Locking Entities

Locking entities stops them from being selected in the viewport, so you can pick out only the ones you mean to edit. Lock a parent and all of its children lock too. You can also lock individual child entities inside a parent.

**To lock entities**

1. In the **Entity Outliner**, click the lock icon beside the entity. A white icon signals that the entity is locked.

1. Click the lock icon again to unlock the entity.

### Search and Filter for Entities

When a level is packed with entities, searching and filtering helps you zero in on the ones you want. Type into the search filter box to track down specific entities.

**To search for an entity by *name***

1. In the **Entity Outliner**, type the entity's name.

1. To filter by component instead, click the filter icon.

1. Type component names into the search field that opens, or scroll through and tick the entities you want. Every entity carrying the chosen component shows up in the results.
**Example**

The results list the entities that carry either the **Camera** or the **Trigger Area** component.

1. Click **Clear** to wipe the search results.

**To search for an entity by *ID***
+ In the **Entity Outliner**, type the entity's full ID. Partial matches and wildcards aren't supported.

You can likewise reorder entities so they line up the way you want them in the **Entity Outliner**.

**To sort entities**

1. In the **Entity Outliner**, click the sort icon.

1. Choose among these options:
   + **Sort: Manually** – Arrange entities by hand. See Reordering Entities.
   + **Sort: A to Z **– List entities alphabetically, ascending.
   + **Sort: Z to A** – List entities in descending order.
   + **Scroll to Selected** – Selecting an entity in the viewport makes the **Entity Outliner** scroll to it. Select several and it scrolls to the last one you picked.
   + **Expand to Selected** – Selecting an entity in the viewport makes the **Entity Outliner** open up the hierarchy down to any child entities.

You can also jump from an entity in the **Entity Outliner** to the viewport, or the other way around — a real help when a level is large.

**To locate an entity or slice**

1. In the **Entity Outliner**, right-click an entity and choose **Find in viewport**. The viewport pans to that entity.

1. In the **Entity Outliner**, right-click the slice or slice entity and choose **Find slice in Asset Browser**. The **Asset Browser** jumps to the matching slice.

1. In the viewport, right-click a slice or entity and choose **Find in Entity Outliner**. The **Entity Outliner** jumps to the matching item.
