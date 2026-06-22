# Animation Editor Components, Animation Editor Concepts And Terms, Creating Custom Motion Events And Parameters Using C, Creating Eventdata Types ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Animation Editor Components; Animation Editor Concepts and Terms; Creating Custom Motion Events and Parameters Using C\+\+; Creating EventData Types; Creating Motion Events.

## Animation Editor Components

### Animation Editor Components

****

| --- |
| This feature is in [preview](ly-glos-chap.html#preview) release and is subject to change.  |

An entity can take on any of the **Animation Editor** components listed below. With them attached, you can then point to the actor file, the animation graph file, the motion file, or an attachment.

For more information, see the following components:
+ **[Actor](component-actor.md)**
+ **[AnimGraph](component-animgraph.md)**
+ **[Attachment](component-attachment.md)**
+ **[Simple Motion](component-simple-motion.md)**

To read more on attaching a component to an entity, see [Adding Components to an Entity](component-working-adding.md).

## Animation Editor Concepts and Terms

### Animation Editor Concepts and Terms

The terms and concepts below appear throughout the **Animation Editor**:

**Topics**
+ [About Animation Graphs](#understanding-animation-graphs)
+ [About Parameters](#animation-graph-parameters)
+ [About Motion Sets](#understanding-motion-sets)
+ [About State Machines](#understanding-state-machines)

**Actor**
Any character holding at least one bone counts as an *actor*. The actor is made up of nodes arranged in a hierarchy. Every node carries a transformation (position, rotation, and scale) and may hold a mesh as well.
The instanced copies of an actor go by *actor instances*. A single soldier instanced 100 times, for instance, can populate an army of identical characters. Since each instance animates on its own, every one of them can behave differently. Each actor instance owns its own transformations while inheriting the same hierarchy as the actor it sprang from.
Actor files carry the `.actor` extension (for example, `hero.actor`).

**Motions**
A motion is a single animation clip, such as a walk loop, an idle motion, and the like. Motions hold transformation animation and/or morph target weight animation. One motion can carry animation data for both the skeletal structure and the morph targets.
Motion files carry the `.motion` extension (for example, `Walk.motion`).

**Animation graphs**
The networks that drive animation are termed animation graphs. They hold the state machines, transitions, conditions, blend trees, and additional nodes. Animation graphs are hierarchical.
Animation graph files carry the `.animgraph` extension (for example, `Main.animgraph`).

**Motion sets**
A motion set holds a roster of motions, where every motion gets its own distinct string ID (for example, `walk`, `idle`, and so on). Nodes within an animation graph can call up motions by that string ID.
Motion sets may be nested. A child set can swap in specific motions for a character while still drawing the remaining motions from its parent set.
Motion set files carry the `.motionset` extension (for example, `MainSet.motionset`).

**Motion events**
Marks placed at particular time values inside motion files are termed *motion events* (also called notifiers or notifications). Every motion event carries a type string (for example, "SOUND") together with a parameter string (for example, "Footstep").
A motion event can sit at a single fixed time or across a range. Those holding one time value are *tick events*; those given explicit start and end times are *ranged events*.
You can define event presets, which are ready-made event types that you drag and drop onto the event tracks. An *event track* groups events you can switch on or off together. You might, say, gather every sound effect onto an event track dedicated to sounds.
Motion event data lives in the motion FBX's `.assetinfo` file.

**Synchronization**
To keep a character's motions aligned while they blend, you can apply either *full clip-base sync* or *sync tracks*. When your character runs, for instance, synchronization keeps the right and left feet aligned.
Full clip-based sync warps the motions so the child motion's playback time shifts at a steady rate.
Sync tracks rely on motion events, where each event flags a specific moment (for example, the instants the right and left feet meet the floor). Also known as phase matching, this approach governs the playback speed on the fly.

**Floats**
A float is a number carrying decimals (for example 1.35 or 1.0.). Since Booleans and integers qualify as floats as well, they too can serve as weight float inputs feeding blending nodes. Any time rounding happens to a float, the **Animation Editor** rounds downward without exception — 2.99, for example, drops to 2.

**Time**
Every time value and duration is given in seconds. A transition time, for example, can be set to 0.3 or 300 ms.

### About Animation Graphs

**Contents**
+ [Animation Graph Nodes](#animation-graph-nodes)

Animation graphs lay out the animation behavior for your game characters. They enumerate the states a character can occupy and spell out the transitions among those states. Every transition can carry a set of conditions that capture the logic governing the transitions.

An animation graph is built from nodes plus the connections joining them. Those connections describe how data flows between nodes or how transitions fire from one node to another.

Two principal node types make up an animation graph:
+ State machines
+ Blend trees

Since animation graphs are hierarchical, you can nest nodes within nodes. Picture one state machine nested inside another, both sitting within a blend tree that itself holds a further blend tree and state machine, and so on down the line. There's no cap on the number of hierarchy levels, though as a best practice you should keep your hierarchy to 20 levels or fewer.

Every animation graph carries a single root node, and that root is a state machine. This root is the default one and can't be removed. The simplest animation graph might hold one state inside this root state machine. That single state could be a motion node, for instance, which emits a pose applied to the character, such as an idle motion.

A motion set has to exist before you can begin adding nodes to an animation graph. With a motion set in place, you can build an animation graph and then bind the motion sets to it through the **Resource Management** pane in the **Anim Graph** window.

### Animation Graph Nodes

Within a state machine, the **Sources** category lets you add these nodes:
+ **Blend Tree**
+ **Entry**
+ **Exit Node**
+ **Hub**
+ **Motion**
+ **State Machine**
+ **Bind Pose**

Within a blend tree, you can add further nodes drawn from these six categories

1. **Sources**
   + **Float Constant**
   + **Parameters**
   + **Blend Tree**
   + **Entry**
   + **Motion Frame**
   + **Exit Node**
   + **Motion**
   + **State Machine**
   + **Bind Pose**

1. **Blending**
   + **Pose Subtract**
   + **Morph Target**
   + **Pose Mask**
   + **Blend N**
   + **Blend Two (Legacy)**
   + **Blend Space 2D**
   + **Blend Space 1D**
   + **Blend Two**

1. **Controllers**
   + **Transform**
   + **LookAt**
   + **TwoLink IK**
   + **AccumTransform**

1. **Logic**
   + **Pose Switch**
   + **Float Condition**
   + **Float Switch**
   + **Bool Logic**

1. **Math**
   + **Direction to Weight**
   + **Range Remapper**
   + **Vector3 Compose**
   + **Vector2 Compose**
   + **Vector4 Decompose**
   + **Vector4 Compose**
   + **Vector3 Math1**
   + **Vector3 Decompose**
   + **Smoothing**
   + **Float Math2**
   + **Vector2 Decompose**
   + **Vector3 Math2**
   + **Float Math1**

1. **Misc**
   + **Mirror Pose**

### About Parameters

**Contents**
+ [Adding Parameters to an Animation Graph](#adding-parameters-to-an-animation-graph)
+ [Adding a Parameter Node to a Blend Tree](#adding-a-parameter-node-to-your-blend-tree)

As you build your animation graph, parameters give you control over how the animations move between their various states.

A set of conditions can be attached to each transition. Those conditions establish the logical rules for the transition and govern how the animations blend with one another.

A set of parameters drives every transition condition. Your Lumberyard game setup feeds parameter values into the animation graph, and the actor responds to whatever parameters arrive. The game pushes the parameter values to the animation graph, which then reacts to those changes on its own. Among the values you might supply are speed, direction, weapon type, and the like.

You can wire this up in a game level by attaching an **Actor** and an **Animation** component to an entity through the **Entity Inspector**.

For more information, see [Animation Editor Components](char-animation-editor-components.md).

### Adding Parameters to an Animation Graph

The **Parameters** pane is where you add parameters to an animation graph.

**To add a parameter to an animation graph**

1. In Lumberyard Editor, choose **Tools**, **Animation Editor**.

1. In the **Parameters** pane, click the green **+** icon.

1. In the **Create Parameter** dialog box, specify the parameter name, description, and the value type.

To feed input into animation graph nodes, you can pick from these value types:
   + **Float (slider)**
   + **Float (spin box)**
   + **Boolean (checkbox)**
   + **Tag (checkbox)**
   + **Integer (slider)**
   + **Integer (spin box)**
   + **Vector2**
   + **Vector3**
   + **Vector3 gizmo**
   + **Vector4**
   + **String**
   + **Color**
   + **Rotation**
   + **Group**

Naming your parameter types helps flag what each control is for. You might label parameters as `movement_speed`, `movement_direction`, `jumping` and `attacking`, for instance. Wearing the hats of artist and game designer, you choose whichever parameters best steer your animation graph.

![[Create parameters for an animation graph in the Animation Editor.]](animation-editor-parameters-pane.png)

### Adding a Parameter Node to a Blend Tree

Once your parameters exist in the **Parameter** pane, you're free to drop a parameter node into your blend tree.

**To add a parameter node to your blend tree**

1. In the **Animation Editor**, right-click the animation graph grid and choose **Create Node**, **Sources**, **Parameters**.

1. In the **Attributes** pane, click **select parameter** and specify the parameter that you want.

![[Select your parameter in your animation graph in the Animation Editor.]](animation-editor-attributes-pane-02.png)

You can give parameter nodes new names and wire them to feed input into other nodes. In the example below, the **speed_parameter** node supplies input to the blend tree.

![[Use parameter nodes in the Animation Editor to specify parameter types and values for your animation graph.]](animation-editor-blend-tree.png)

### About Motion Sets

A motion set gathers a group of motions, each one pointing to a particular motion file and labeled by a string ID such as *idle_motion1*. When building motion nodes, what you supply is the motion's string ID rather than the motion file itself. The same animation graph can pair with different motion sets. You could, for example, author one animation graph defining the animation behavior of a controllable human character and reuse that same graph on a frog. Since a frog moves unlike a human, you would assign the frog its own motion sets. Sharing animation graphs across characters means you avoid authoring a separate graph for each character type.

Pairing an animation graph and a chosen motion set onto a particular actor instance yields what's called an *animation graph instance*. Each such instance carries its own distinct set of parameter values. An army of 100 soldiers, for instance, runs on 100 separate animation graph instances, letting you animate every soldier on its own.

Motion sets can be hierarchical as well. A child motion set can override certain motions inherited from its parent. Apply a child motion set to a character and it draws every motion shared by the parent except those the child set specifies. You might, for example, build a character that reuses 90% of the parent's motions yet carries custom motions all its own.

### About State Machines

A state machine holds a collection of states joined together by transitions. Each transition runs from one node to another and carries properties such as how long the transition takes. As the animation shifts from one state to the next, the transition blends the outputs of both states together.

Transition conditions are the conditions tied to a given transition. They might, for example, weigh one parameter value against another to check whether that parameter exceeds the specified value. Meeting the condition fires the trigger for the transition. If the speed parameter rises above 0, for instance, a character moves from an idle to a run state. A single transition can carry several conditions, and the transition fires only once every condition is satisfied.

## Creating Custom Motion Events and Parameters Using C\+\+

### Creating Custom Motion Events and Parameters Using C++

You're able to write your own event classes with custom parameters and reflect them into the edit context so they're usable in Animation Editor. Defining motion events ahead of time with known parameters cuts the performance cost of complex parameters and lowers the chance of human error.

Within Animation Editor, users can do the following with the events and parameters you've made:
+ Pick which events get attached to motions
+ Supply their own parameter values
+ When two events share the same timing, tack extra parameters onto one event rather than spinning up duplicate events
+ Spin up events that carry complex parameters in short order
+ Color-code motion events with hues of their choosing, building a color scheme that means something to them
+ Persist the event and parameter details to an XML file for later reloading

**Topics**
+ [Creating Motion Events](char-animation-editor-custom-events-parameters-creating-motion-events.md)
+ [Creating EventData Types](char-animation-editor-custom-events-parameters-creating-eventdata-types.md)

## Creating EventData Types

### Creating EventData Types

`EventData` types can be authored either inside a standalone gem or right within a game project's code. A single parameterized motion event may hold more than one `EventData` object, which lets users bind any number of `EventData` objects to one event.

The `EMotionFX::EventData` class lays out a collection of parameters and values dispatched whenever an event fires. Serving as the base for every event data type, the `EventData` class sits at the root. The complete source lives in the `lumberyard_version\dev\Gems\EMotionFX\Code\EMotionFX\Source\EventData.*` files.

**To create an EventData type**

1. Based on the criteria below, derive a subclass from either the `EventData` class or the `EventDataSyncable` class:
   + For general-purpose parameters, subclass the `EventData` type.
   + For parameters for the sync track, use the `EventDataSyncable` class. These parameters are for synchronizing blended motions.

In the snippet below, the `EventDataSyncable` class is subclassed to build a `LeftFootEvent` standing in for a left footstep.

```
   class LeftFootEvent final
       : public EMotionFX::EventDataSyncable
   {
   public:
       AZ_RTTI(LeftFootEvent, "{117454DC-0675-483E-843E-841C57A4354D}", EventDataSyncable);

LeftFootEvent() = default;
   ...
   ```

1. Provide an implementation of the `Equal` function in the subclass. The `Equal` function checks whether a pair of `EventData` instances match and drives the deduplication of `EventData` instances.

The sample below tests whether the incoming `EventData` happens to be a `LeftFootEvent`.

```
   bool Equal(const EventData& rhs, const bool /*ignoreEmptyFields*/) const override
   {
       // All LeftFootEvents are equal.
       const LeftFootEvent* rhsEvent = azrtti_cast<const LeftFootEvent*>(&rhs);
       return rhsEvent != nullptr;
   }
   ```

For more information about the `Equal` function, see [More About the Equal Function](#char-animation-editor-custom-events-parameters-the-equal-function).

1. Provide a `Reflect` method that reflects the type into the [Serialization Context](component-entity-system-reflection-serialization-context.md) and [Edit Context](component-entity-system-reflection-edit-context.md) contexts.

As you reflect the event into the edit context, attach the `Creatable` attribute to `ClassElement`. Doing so surfaces the `EventData` type in the Animation Editor's **Motion Events** tab, letting users pick it.

The code below reflects the `LeftFootEvent` into both the serialize and edit contexts.

```
   ...
   static void Reflect(AZ::ReflectContext* context)
   {
       AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(context);
       if (!serializeContext) return;

serializeContext->Class<LeftFootEvent, EventDataSyncable>()->Version(1);

AZ::EditContext* editContext = serializeContext->GetEditContext();
       if (!editContext) return;

editContext->Class<LeftFootEvent>("LeftFootEvent", "")
           ->ClassElement(AZ::Edit::ClassElements::EditorData, "")
               ->Attribute(AZ::Edit::Attributes::AutoExpand, true)
               ->Attribute(AZ::Edit::Attributes::Visibility, AZ::Edit::PropertyVisibility::ShowChildrenOnly)
               ->Attribute(AZ_CRC("Creatable", 0x47bff8c4), true);
   }
   ...
   ```

1. To attach the event to a motion, call the `FindOrCreateEventData` template, which takes any subclass of `EventData`.

```
   ...
   auto footstepData = GetEMotionFX().GetEventManager()->FindOrCreateEventData<LeftFootEvent>();
   motion->GetEventTable()->FindTrackByName("Sound")->AddEvent(0.2f, footstepData);
   ...
   ```

### Example

The sample below presents the finished `LeftFootEvent` example `EventData` subclass together with the code that attaches the event to a motion.

```
class LeftFootEvent final
    : public EMotionFX::EventDataSyncable
{
public:
    AZ_RTTI(LeftFootEvent, "{117454DC-0675-483E-843E-841C57A4354D}", EventDataSyncable);

LeftFootEvent() = default;

static void Reflect(AZ::ReflectContext* context)
    {
        AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(context);
        if (!serializeContext) return;

serializeContext->Class<LeftFootEvent, EventDataSyncable>()->Version(1);

AZ::EditContext* editContext = serializeContext->GetEditContext();
        if (!editContext) return;

editContext->Class<LeftFootEvent>("LeftFootEvent", "")
            ->ClassElement(AZ::Edit::ClassElements::EditorData, "")
                ->Attribute(AZ::Edit::Attributes::AutoExpand, true)
                ->Attribute(AZ::Edit::Attributes::Visibility, AZ::Edit::PropertyVisibility::ShowChildrenOnly)
                ->Attribute(AZ_CRC("Creatable", 0x47bff8c4), true);
    }

bool Equal(const EventData& rhs, const bool /*ignoreEmptyFields*/) const override
    {
        // all LeftFootEvents are equal
        const LeftFootEvent* rhsEvent = azrtti_cast<const LeftFootEvent*>(&rhs);
        return rhsEvent != nullptr;
    }

size_t HashForSyncing(bool isMirror) const override { return isMirror ? 1 : 0; }

protected:
    LeftFootEvent(const size_t /*hash*/) : LeftFootEvent() {}
};

auto footstepData = GetEMotionFX().GetEventManager()->FindOrCreateEventData<LeftFootEvent>();
motion->GetEventTable()->FindTrackByName("Sound")->AddEvent(0.2f, footstepData);
```

### More About the Equal Function

Whether two `EventData` instances are equal is what the `Equal` function determines.

**Syntax**

```
virtual bool Equal(const EventData& rhs, bool ignoreEmptyFields = false) const = 0;
```

EMotion FX leans on the `Equal` method to strip duplicate instances of `EventData` subclasses. The `AnimGraphMotionCondition` class draws on it too, for its motion event matching logic.

While Event Manager pulls in a `.motion` file and deserializes its event-track motion events, `EventManager::FindOrCreateEventData` runs over each `EventData` instance.

The `EventManager` keeps a roster of the `EventData` instances currently in use and tries to locate one for which calling `Equal(loadedEventData)` comes back true. Once the `EventManager` turns up an equal `EventData` instance, it throws away the duplicate.

Whenever `AnimGraphMotionCondition` evaluates a motion event, `AnimGraphMotionCondition::TestCondition` invokes the `Equal` method with `ignoreEmptyFields` set to `true`. Setting `ignoreEmptyFields` allows partial matching across `EventData` instances. Should one field hold a string, for instance, and that string is empty in the condition, then any value in that field counts as a match.

### Synchronizing Blended Motions

Building on the base `EventData` class, the `EMotionFX::EventDataSyncable` class adds capabilities that enable events driving motion synchronization behavior. Reach for the `EventDataSyncable` class when you need parameters for synchronizing blended motions. It invokes `HashForSyncing` against the sync tracks of two separate motions, weighs the outcomes, and turns up events that match on their hash value.

For source code, see `lumberyard_version\dev\Gems\EMotionFX\Code\EMotionFX\Source\EventDataSyncable.*`.

### Mirroring

`EMotionFX` lets you mirror motions through code. As a motion is mirrored, its sync events have to be mirrored alongside it. To flag that mirroring, the `HashForSyncing` method takes an `isMirror` parameter.

Picture, for instance, using an `EventDataSyncable` subclass to mirror a horse's gait. An integer field stands in for the horse's feet following the convention below.

```
0=left rear
1=right rear
2=left front
3=right front
```

Write your `HashForSyncing` as shown below.

```
size_t HashForSyncing(bool isMirror) const
{
    if (!isMirror)
    {
        return m_footIndex;
    }
    // Translate left foot (an even foot index) to right foot, and vice
    // versa
    return (m_footIndex % 2 == 0) ? m_footIndex + 1 : m_footIndex - 1;
}
```

By default, `HashForSyncing` hands back the hash of the type's type ID and pays no attention to the `isMirror` parameter.

## Creating Motion Events

### Creating Motion Events

Deriving from `EMotionFX::Event`, the `EMotionFX::MotionEvent` class captures an event occurring at a set time or span of time over the course of a motion.

Among the things a motion event might trigger are playing a footstep sound, spawning a particle system, or running a script. Since motion events are entirely generic, EMotion FX leaves their handling to you — you have to create and handle whatever events your game calls for.

Every motion event holds a list of [`EventData`](char-animation-editor-custom-events-parameters-creating-eventdata-types.md) instances bound to it. An event handler reads that `EventData` list to carry out the necessary actions.

A motion event table stores all motion events. That table (see `Motion.h`) holds the data for the event types and parameters that events can share among themselves.

For listening to motion events, hook into the `ActorNotificationBus` and supply an implementation of `OnMotionEvent()`.

For details on building `EventData` instances and attaching motion events to a motion, see [Creating EventData Types](char-animation-editor-custom-events-parameters-creating-eventdata-types.md).

**Topics**
+ [MotionEvent Public Member Functions](char-animation-editor-custom-events-parameters-motionevent-public-member-functions.md)
