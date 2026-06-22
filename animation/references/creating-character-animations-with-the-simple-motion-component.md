# Creating Character Animations With The Simple Motion Component, Debugging Issues, Common Tasks Ebuses And Handlers, Direct Access To Ebus Handlers

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Creating Character Animations with the Simple Motion Component; Debugging Issues; Common Tasks, EBuses, and Handlers; Direct Access to EBus Handlers.

## Creating Character Animations with the Simple Motion Component

### Creating Character Animations with the Simple Motion Component

You can drive character animation through the Track View by attaching the **Simple Motion** component along with the **Actor** component to an entity. After that, drop the entity into a track view sequence and pick the motions you want the character to play. Adding a motion track to the sequence lets the Track View animate the **Simple Motion** component through these properties:
+ **Motion**
+ **Play speed**
+ **Play time**
+ **Blend in time**
+ **Blend out time**

For details, see the **[Simple Motion](component-simple-motion.md)** component.

**Note**
The **Play speed** property stays fixed at `0.0`. That happens because the Track View writes a fresh **Play time** value every frame to drive how the motion plays back. As a result, you can scrub and play in the Track View and still get playback in the game.
Dropping the **Simple Motion** component into a track view sequence turns on the **Preview in Editor** property automatically.

The procedure that follows is built around [Starter Game](sample-level-starter-game.md).

**To add the Simple Motion component in the Track View editor**

1. Right-click inside the viewport in Lumberyard Editor and pick **Create entity**.

1. Give the entity a name.

1. From the **Entity Inspector**, click **Add Component** and pick the **Simple Motion** component.

1. Attach the **[Actor](component-actor.md)** component.

1. On the **Actor** component, set **Actor asset** to an actor file — the `Jack.fbx` file works as an example.
**Example**

Your entity should resemble the following.
![[Components for the entity to add to the track view sequence.]]

1. From Lumberyard Editor's **Tools** menu, open **Track View**.

1. Press the **Add Sequence** icon ![[Add track view sequence icon]], type a sequence name, and confirm with **OK**.

1. With the entity selected in the viewport, right-click the sequence and pick **Add Selected Entity**.

The entity, together with its components, is now part of the track view sequence.
![[Entity and components added to the track view sequence.]]

1. Right-click **Simple Motion**, pick **Add Track**, and then pick the **Motion** option.

1. On the timeline, under **Simple Motion**, double-click to drop a key.

1. Select the key, and in the **Key Properties** dialog box fill in the following:

1. For **Motion**, press the folder icon and point to the motion file, for instance `jack_idle_to_walk.motion`.

1. Set whichever parameters you need, such as **Start Time** and **End Time**.
**Note**
Turning on the **Loop** parameter keeps the motion playing for as long as the track view sequence runs.
**Example**
![[Key properties for the first motion.]]

1. Press the play icon ![[Play the track view sequence]] to watch the animation play in the sequence. Dragging the Track View needle along the timeline works too.
**Example**

Below, the actor plays the idle-to-walk motion.
![[Example animation of a single motion in the track view sequence.]]

**Note**
Editing properties in the Track View overwrites the entity's original property values without restoring them. For instance, setting **Start time** to `3.0` in the Track View pushes that change into the **Simple Motion** component properties shown in the **Entity Inspector**. If you plan to reuse an entity that carries a **Simple Motion** component once a sequence is finished, update the **Play speed** parameter — it always snaps back to zero in the Track View. Alternatively, just avoid reusing entities this way.

### Blending Motions in the Track View Editor

For blending, the **Simple Motion** component handles two motions at once: the one currently playing and the one played just before it. This lets your actor transition smoothly between motions — say, easing from a walk into a run.

Simple animation blending comes from the **Blend In Time** and **Blend Out Time** properties.
+ **Blend In Time** – Sets the duration, from zero up to one second, over which the chosen motion eases fully in.
+ **Blend Out Time** – Sets the duration, from one second down to zero, over which a motion eases fully out.

To blend a pair of motions, line them up so they overlap, then set the outgoing motion's **Blend Out Time** to `0.33` seconds and the incoming motion's **Blend In Time** to `0.33` seconds. The two motions then chain together cleanly within the track view sequence.

**Note**
To have your animation begin the moment the game starts, click the **Edit Sequence** icon ![[Edit track view sequence icon]], then in the **Edit Sequence** dialog box turn on **Autostart** and confirm with **OK**. For details, see [Setting Sequence Properties](cinematics-sequence-props.md).
The **Blend In Time** and **Blend Out Time** parameters act on the bone weights you defined in your DCC.

**To blend motions in the Track View Editor**

1. Double-click the first key and, for **Blend Out Time**, type `0.33`. The first motion, `jack_idle_to_walk.motion`, can now blend into the next one.
**Example**
![[Key properties for the first motion for blending.]]

1. On the **Simple Motion** track, double-click the timeline to drop a second key.

1. Double-click that key again, and in the **Key Properties** dialog box set the following:

1. For **Motion**, press the folder icon and point to the next motion, such as the `jack_strafe_run_forwards.motion` file.

1. Fill in whichever parameters you need, such as **Start Time** and **End Time**. For **Blend In Time**, type `0.33`. That leaves enough room to overlap the previous motion.
**Example**

![[Key properties for the second motion for blending.]]

1. Drag the second key so that it overlaps the first motion track.

1. Repeat steps 2 through 4 to layer in more motions. For a motion that is winding down, enter `0.33` in **Blend Out Time**; for the motion that picks up next, enter `0.33` in **Blend In Time**.
**Example**

Below is a timeline that blends four motions together.
![[Timeline in a track view sequence with four motions.]]

1. Press the play icon to watch the track view sequence. You can also drag the Track View needle along the timeline. The motions blend into one another across the sequence.
**Example**
![[Example of blending motions together in the track view sequence.]]

## Debugging Issues

### Debugging Issues

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

To help you track down and resolve performance problems, Lumberyard ships with the following built-in debugging and profiling tools.
+ [Character skeleton debugging] – Debug character skeleton problems with the `p_draw_helpers` console variable.
+ [Cinematics debugging](cinematics-debugging.md) – Debug cinematics issues.
+ [Mannequin debugging] – Debug Mannequin system issues.
+ [Particle debugging](particle-debugging.md) – Debug particles.
+ [Vegetation debugging](vegetation-debugging.md) – Debug vegetation objects.

**Topics**
+ [Crash logging](#debugging-crash-logging)
+ [Using Console Debug Views](#debugging-debug-views)
+ [Using the `sys_asserts` Console Variable (CVAR)](debugging-using-asserts.md)

### Crash logging

You can switch on logging and reporting for crashes in the Lumberyard Editor or in your Lumberyard game by changing the `sys_dump_type` console variable. How much crash detail you get back depends on the value you set:
+ `0` – Disable crash reporting.
+ `1` – Generate a stack trace on crash
+ `2` – Generate a stack trace and limited variable information.
+ `3` – Full crash dump of the stack trace, variable information, and all memory.

The crash logs land in the `Cache\project_name\platform\user\log\error.log` file.

Out of the box, a crash dump carries only the main thread's call stack. To capture stack traces from auxiliary threads as well, set the `sys_dump_aux_threads` console variable to `1`.

### Using Console Debug Views

While you're in gameplay mode (**Ctrl+G**), the viewport window shows debugging information by default. Toggle that information on or off with the tilde (**~**) key. The console variables and values below produce viewport viewing modes that come in handy for debugging.
+ `e_Camerafreeze 1` – Locks the camera in place so you can inspect what it renders and what gets occluded from its vantage point. Handy as well for working out object culling and LOD problems.
+ `e_DefaultMaterial 1` – Coats every surface in the level with one plain, flat, gray material.
+ `e_memoryProfiling 1` – Puts onscreen readouts of the GPU memory consumed by textures and buffers.
![[Using the e_memoryProfiling console variable to display VRAM usage.]]
+ `e_TerrainBBoxes` – Draws the bounding boxes of the terrain.
+ `p_debug_joints 1` – Reports each object's mass in kilograms along with the joint tied to it. Seeing the joints first requires `p_draw_helpers 1` to be on.
+ `p_draw_helpers 1` – Draws the physics proxy meshes on top of the render geometry.
+ `r_DisplayInfo 0` – Turns the debugging text off.
+ `r_DisplayInfo 1 | 2 | 3 | 4` – Turns on debugging text at differing levels of detail. It reports memory use, frame rate, triangle count, visible light sources, and draw-call count. A value of `2` shows fuller detail; a value of `3` shows only frames per second (FPS) and frame time in milliseconds.
+ `r_wireframe 1 | 2` – A value of `1` renders the level as wireframe; a value of `2` renders it in vertex mode. Either way, hidden objects are included.
+ `r_ShowLines 2` – Lays the wireframe over only the front-facing geometry. Whatever sits behind that geometry goes unrendered.
+ `r_TexBindMode 6` – Coats every surface in the level with a plain, flat, gray material that carries normal-map information.

### Using DebugDraw Console Variables

To surface information about your level, use the following console variables and values.
+ `e_DebugDrawLodMinTriangles 1000` – Skips the debug text on any object holding fewer than 1000 triangles.
+ `e_DebugDraw 1` – Shows the name of the `.cgf` in use, the polycount, and the LOD.
+ `e_DebugDraw 2` – Displays a color-coded polygon count.
+ `e_DebugDraw 3` – Displays a color-coded LOD count. Flashing color indicates a single LOD.
+ `e_DebugDraw 4` – Displays object texture memory usage.
+ `e_DebugDraw 5` – Displays a color-coded number of render materials.
+ `e_DebugDraw 6` – Displays ambient color.
+ `e_DebugDraw 7` – Display triangle count, number of render materials, and texture memory.
+ `e_DebugDraw 8` – Displays RenderWorld statistics (with view cones).
+ `e_DebugDraw 9` – Displays RenderWorld statistics (with view cones without lights).
+ `e_DebugDraw 10` – Displays render geometry with simple lines and triangles.
+ `e_DebugDraw 11` – Displays render occlusion geometry.
+ `e_DebugDraw 12` – Displays render occlusion geometry without render geometry.
+ `e_DebugDraw 13` – Displays occlusion amount (used during AO computations).
+ `e_DebugDraw 15` – Displays helpers.
+ `e_DebugDraw 16` – Displays debug gun.
+ `e_DebugDraw 17` – Displays streaming information (buffer sizes).
+ `e_DebugDraw 18` – Displays streaming information (required streaming speed).
+ `e_DebugDraw 19` – Displays physics proxy triangle count.
+ `e_DebugDraw 20` – Displays object instant texture memory usage.
+ `e_DebugDraw 21` – Displays animated object distance to camera.
+ `e_DebugDraw 22` – Display object's current LOD vertex count.
+ `e_DebugDraw 23` – Display object in red if it is casting a shadow.
+ `e_DebugDraw 24` – Display objects with 0 LOD with red text.
+ `e_DebugDraw 25` – Display objects with 0 LOD with red text and objects with 1 LOD with blue text.

### Using GBuffer Console Variables

To surface materials, colors, shadows, albedo, and other traits across your level, use the following console variables and values.
+ `r_DebugGBuffer 1` – Displays the normals across every asset in the level.
+ `r_DebugGBuffer 2` – Displays how rough or glossy the surfaces are.
+ `r_DebugGBuffer 3` – Shows the specular color of materials.
+ `r_DebugGBuffer 4` – Shows the albedo of all surfaces in the level.
+ `r_DebugGBuffer 5` – Shows the lighting model in the level. Gray = standard | Yellow = transmittance | Blue = POM self-shadowing.
+ `r_DebugGBuffer 6` – Shows the translucency values that are set on assets in the level. Black = none.
+ `r_DebugGBuffer 7` – Shows self-shadowing of materials that use Offset Bump mapping or Parallax Occlusion Mapping.
+ `r_DebugGBuffer 8` – Shows in red and yellow any asset that uses SSS. The brighter the color, the higher the SSS index.
+ `r_DebugGBuffer 9` – Shows whether specular colors are in a reasonable range as follows:
  + **Blue** – The specular color is too low.
  + **Orange** – The specular color is too high for dielectric materials.
  + **Pink** – The specular color is valid only for rusted or oxidized metals.

## Common Tasks, EBuses, and Handlers

### Common Tasks, EBuses, and Handlers

What follows are several routine game-programming jobs along with the EBuses and handlers you can lean on to build them.

### Detect Mouse, Keyboard, or Other Button Events

****

| --- |--- |
| Bus | AZ::InputEventNotificationBus |
| Events | OnPressed, OnHeld, OnReleased |
| File | InputEventBus.h |

Lean on these events to catch the moment a mouse, keyboard, or other button is pressed, held, or let go.

### Detect Entity or Component Readiness

****

| --- |--- |
| Bus | LmbrCentral::MeshComponentNotificationBus |
| Events | OnMeshCreated, OnMeshDestroyed |
| File | MeshComponentBus.h |

Visual data can still be loading even once an entity exists and its components are active. The `OnMeshCreated` event fires the instant the mesh has finished being built. That's handy when you need to reach the underlying `ICharacterInstance` and `ISkeletonAnim` members so you can drive animations. More broadly, it's a useful point to mark a component or entity as "alive" or game ready, however your application chooses to define that.

### Detect When a Member Joins or Leaves a Session

****

| --- |--- |
| Bus | GridMate::SessionEventBus |
| Events | OnMemberJoined, OnMemberLeaving |
| File | Session.h |

The `SessionEventBus` lets you catch a member joining or departing a network session. For documentation on this EBus, see [Reacting to Session Events](network-session-service-events.md) in the [Using Lumberyard Networking](network-intro.md).

### Get and Set Physics Characteristics

****

| --- |--- |
| Bus | LmbrCentral::PhysicsComponentRequestBus |
| Methods | AddImpulse, GetMass, SetMass, GetVelocity, SetVelocity, etc. |
| File | PhysicsComponentBus.h |

You'll find helpful methods on the `PhysicsComponentRequestBus` for reading or writing an object's physical traits, including mass, density, velocity, and water damping. To see how holding a pointer straight to the underlying handler improves access to functions such as `GetVelocity`, see [Direct Access to EBus Handlers](ebus-handlers-direct-access.md).

### Get Notifications for Animation Events

****

| --- |--- |
| Bus | LmbrCentral::CharacterAnimationNotificationBus |
| Event | OnAnimationEvent |
| File | CharacterAnimationBus.h |

When you've configured animations in the `.animevents` file through Geppetto, an `OnAnimationEvent` event fires for every animation event as the animation plays. Watch it to receive animation-event notifications. Whatever string you set for the animation event in Geppetto lives in the `LmbrCentral::AnimationEvent::m_animName` variable.

### Get or Set the Location of an Entity in the World

****

| --- |--- |
| Bus | AZ::TransformBus |
| Methods | GetWorldX, SetWorldX, GetWorldY, SetWorldY, etc. |
| File | TransformBus.h |

A wide range of helpful methods sits on the `TransformBus` for reading or writing the entity's place in the world, such as its xyz-axis positions. To see how a pointer aimed straight at the entity's transform sharpens access to functions such as `GetBasisY` (the entity's forward vector), see [Direct Access to EBus Handlers](ebus-handlers-direct-access.md).

### Manually Play Animations

****

| --- |--- |
| Bus | LmbrCentral::SkinnedMeshComponentRequestBus |
| Method | GetCharacterInstance |
| File | SkinnedMeshComponent.h |

For hand-driven animation, work through the `ISkeletonAnim` on the character instance. You pull the `ISkeletonAnim` out of the `ICharacterInstance` with `ICharacterInstance::GetISkeletonAnim()`.

### Use an EBus from Another Component

****

| --- |--- |
| Bus | AZ::EntityBus |
| Events | OnEntityActivated, OnEntityDeactivated |
| File | EntityBus.h |

Both the `OnEntityActivated` and `OnEntityDeactivated` events fire once every component on an entity has run its `Activate()` or `Deactivate()` function. They come in handy when your component wants to use an EBus that a sibling component already configured inside its `Activate()` function.

### Use Tick Events

****

| --- |--- |
| Bus | AZ::TickBus |
| Event | OnTick |
| File | TickBus.h |

A tick is a slice of time produced by the component application. The `OnTick` event announces that the application has emitted a tick, and it fires once per frame. Out of the box, handlers receive events in the order the components were initialized, though you can change that. For more information, see [Tick Bus and Components](component-entity-system-pg-tick-bus.md).

## Direct Access to EBus Handlers

### Direct Access to EBus Handlers

While the application runs, EBuses act as the communication spine between a component and the other noncomponent subsystems. Within a sizable application, EBus traffic can eat up a notable share of CPU and memory. On data-cache (D-Cache)–sensitive hardware like consoles, the volume of data lookups per EBus call can drag performance down. Cutting that lookup count is possible by holding a pointer to the EBus handler rather than calling through the EBus.

An EBus interaction yields the same result as a virtual function call on an EBus handler. That means you can take this route by grabbing a pointer straight to the handler at initialization, then later, at run time, calling the handler's function directly. Since you already know up front whether the handler pointer is null, there's no need to seed a request-bus return value on every call.

The code examples in this document compare the two approaches.

### Using PhysicsComponentRequestBus to Get the Velocity Every Tick

This first example reads the velocity indirectly through the physics component EBus.

```
class PlayerAnimationController : public AZ::Component, private AZ::TickBus::Handler
{
public:
    // AZ::Component
    void Activate() override
    {
        AZ::TickBus::Handler::m_tickOrder = AZ::ComponentTickBus::TICK_PHYSICS + 1; // To be updated after the velocity is determined.
        AZ::TickBus::Handler::BusConnect(); // for OnTick
    }

void Deactivate() override;
    {
        AZ::TickBus::Handler::BusDisconnect();
    }
private:
    // AZ::TickBus::Handler
    void OnTick(float deltaTime, AZ::ScriptTimePoint time) override
    {
        // Get the velocity indirectly by using the physics component EBus.
        AZ::Vector3 velocity = AZ::Vector3::CreateZero();
        EBUS_EVENT_ID_RESULT(velocity, GetEntityId(), LmbrCentral::PhysicsComponentRequestBus, GetVelocity);

// Do something with velocity here.
    }
};
```

This next example calls `FindFirstHandler()` to cache the handler, then reads the velocity by invoking the handler directly.

```
class PlayerAnimationController : public AZ::Component, private AZ::TickBus::Handler, private AZ::EntityBus::Handler
{
public:
    // AZ::Component
    void Activate() override
    {
        AZ::EntityBus::Handler::BusConnect(GetEntityId()); // For OnEntityActivated/OnEntityDeactivated.
    }

void Deactivate() override;
    {
        AZ::EntityBus::Handler::BusDisconnect(GetEntityId());
    }
private:
    // AZ::EntityBus::Handler
    void OnEntityActivated(const AZ::EntityId &parentEntityId) override
    {
        // Do this after all the other entity's components have been activated so that the
        // physics component has been already attached to the EBus.
        m_physicsComponentRequests = LmbrCentral::PhysicsComponentRequestBus::FindFirstHandler(GetEntityId());
        AZ::TickBus::Handler::m_tickOrder = AZ::ComponentTickBus::TICK_PHYSICS + 1; // To be updated after the velocity is determined.
        AZ::TickBus::Handler::BusConnect(); // For OnTick.
    }

void OnEntityDeactivated(const AZ::EntityId &parentEntityId) override
    {
        AZ::TickBus::Handler::BusDisconnect();
        m_physicsComponentRequests = nullptr;
    }

// AZ::TickBus::Handler
    void OnTick(float deltaTime, AZ::ScriptTimePoint time) override
    {
        // Get the velocity directly from the physics component handler.
        AZ::Vector3 velocity = m_physicsComponentRequests != nullptr ? m_physicsComponentRequests->GetVelocity() : AZ::Vector3::CreateZero();

// Do something with velocity here.
    }

LmbrCentral::PhysicsComponentRequests *m_physicsComponentRequests = nullptr;
};
```

### Using TransformBus to Get the WorldTransform's Forward Vector Every Tick

In this example the world transform's forward vector is obtained indirectly through the transform EBus.

```
class PlayerAnimationController : public AZ::Component, private AZ::TickBus::Handler
{
public:
    // AZ::Component
    void Activate() override
    {
        AZ::TickBus::Handler::m_tickOrder = AZ::ComponentTickBus::TICK_PHYSICS + 1; // // To be updated after the velocity is determined.
        AZ::TickBus::Handler::BusConnect(); // for OnTick
    }

void Deactivate() override;
    {
        AZ::TickBus::Handler::BusDisconnect();
    }
private:
    // AZ::TickBus::Handler
    void OnTick(float deltaTime, AZ::ScriptTimePoint time) override
    {
        // Get the forward vector indirectly by using the transform EBus.
        AZ::Transform worldTransform = AZ::Transform::Identity();
        EBUS_EVENT_ID_RESULT(worldTransform, GetEntityId(), AZ::TransformBus, GetWorldTM);
        AZ::Vector3 forward = worldTransform.GetBasisY();

// Do something with "forward" here.
    }
};
```

This final example caches the handler and invokes it directly. Since every entity owns a transform, the entity already exposes an API operation for reaching the transform, so neither the EBus nor the `FindFirstHandler` function is needed.

```
class PlayerAnimationController : public AZ::Component, private AZ::TickBus::Handler, private AZ::EntityBus::Handler
{
public:
    // AZ::Component
    void Activate() override
    {
        AZ::EntityBus::Handler::BusConnect(GetEntityId()); // for OnEntityActivated/OnEntityDeactivated
    }

void Deactivate() override;
    {
        AZ::EntityBus::Handler::BusDisconnect(GetEntityId());
    }
private:
    // AZ::EntityBus::Handler
    void OnEntityActivated(const AZ::EntityId &parentEntityId) override
    {
        m_worldTransform = &GetEntity()->GetTransform()->GetWorldTM();
        AZ::TickBus::Handler::m_tickOrder = AZ::ComponentTickBus::TICK_PHYSICS + 1; // To be updated after the velocity is determined.
        AZ::TickBus::Handler::BusConnect(); // for OnTick
    }

void OnEntityDeactivated(const AZ::EntityId &parentEntityId) override
    {
        AZ::TickBus::Handler::BusDisconnect();
        m_worldTransform = nullptr;
    }

// AZ::TickBus::Handler
    void OnTick(float deltaTime, AZ::ScriptTimePoint time) override
    {
        // Get the forward vector directly from the AZ::Transform.
        AZ::Vector3 forward = m_worldTransform->GetBasisY();

// Do something with "forward" here.
    }

const AZ::Transform *m_worldTransform = nullptr;
};
```
