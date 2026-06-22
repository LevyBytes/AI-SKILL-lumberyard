# Usage And Examples, Editing Components In The Viewport, Enabling And Disabling Effect Groups, Setting Effect Strength Based On Camera Distance ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Usage and Examples; Editing Components in the Viewport; Enabling and Disabling Effect Groups; Setting Effect Strength Based on Camera Distance; Disabling and Enabling Components on Entities; Enabling Viewport Interaction Model; Environment Lighting; Local Environment Lighting.

## Usage and Examples

### Usage and Examples

This section walks through C++ examples covering how to declare and configure an EBus, write a handler, send messages, and pick up return values. For information about using EBuses in Lua, see [Using EBuses in Lua](lua-scripting-ces-using-ebuses.md).

**Topics**
+ [Declaring an EBus](#ebus-usage-and-examples-declaring)
+ [EBus Configuration Options](#ebus-usage-and-examples-config-options)
+ [Implementing a Handler](#ebus-in-depth-handler)
+ [Sending Messages to an EBus](#ebus-usage-and-examples-messages)
+ [Retrieving Return Values](#ebus-usage-and-examples-return)
+ [Return Values from Multiple Handlers](#ebus-usage-and-examples-multiple)
+ [Asynchronous/Queued Buses](#ebus-usage-and-examples-queued)

### Declaring an EBus

Declaring an EBus looks a lot like declaring any virtual interface class in C++. The difference is that you get configuration options governing both the EBus's compile-time generation and its runtime behavior.

Below is a simple example pairing a basic interface with its EBus.

```
class ExampleInterface : public AZ::EBusTraits
{
public:
    // ------------------ EBus Configuration -------------------
    // These override the defaults in EBusTraits.

// One handler per address is supported.
    static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Single;

// The EBus contains a single address.
    static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::Single;
    // ------------------------ Other -------------------------

virtual ~ExampleInterface() { };

// ------------------ Handler Interface -------------------
    // Handlers inherit from ExampleInterfaceBus::Handler

// Handlers are required to implement this because it's pure virtual.
    virtual void DoSomething() = 0;

// Handlers can override this, but are not required to.
    virtual void SomeMessage() { }

// Returns a value and has a parameter.
    virtual bool ReturnsValue(int x) = 0;
};

using ExampleInterfaceBus = AZ::EBus<ExampleInterface>;
```

**Tip**
Give your EBuses descriptive names and steer clear of overloaded functions. Clear, descriptive function names head off future API name collisions when classes inherit your EBus interfaces. Skipping overloaded functions makes your EBuses nicer to work with. That matters most from scripting environments like Lua, where descriptive names sharpen readability and clarity. For more information, see [Components and EBuses: Best Practices](component-entity-system-pg-components-ebuses-best-practices.md).

### EBus Configuration Options

Configuration options are central to steering how the EBus behaves. The options that appeared in the prior example are spelled out in the sections that follow.

### HandlerPolicy

The `HandlerPolicy` trait sets how many handlers attach to an EBus address and the order in which handlers at a given address get events. The following example calls for a [single handler](ebus-in-depth.md#ebus-in-depth-configuration-single):

```
// One handler per address is supported.
static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Single;
```

There are two common uses for the `HandlerPolicy`:
+ A singleton pattern where assorted systems post messages or requests to one system somewhere else in the codebase.
+ A setup in which one particular component or entity services the EBus messages. You might, for example, have a mesh component that owns an entity; that mesh component fields every mesh-related query aimed at the entity's ID.

### Address Policy

The `AddressPolicy` trait sets how many addresses live on the EBus. The following example calls for just a single address, so no ID is needed.

```
// The EBus contains a single address.
static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::Single;
```

Real-world reasons to use a single-address policy cover any global EBus that isn't bound to a particular entity, application-specific ID, or object.

### EBusAddressPolicy Options

The `EBusAddressPolicy` offers these options:
+ **`Single`** – The EBus uses a single address. No ID is involved. It can run with a [single handler](ebus-in-depth.md#ebus-in-depth-configuration-single) or [many handlers](ebus-in-depth.md#ebus-in-depth-configuration-many).
+ **`ById`** – The EBus carries multiple addresses. When events are broadcast without an ID, the order addresses are notified in is left unspecified.
+ **`ByIdAndOrdered`** – The EBus carries multiple addresses. Here, though, broadcasting events without an ID lets us govern the order individual addresses are notified in. The `BusIdOrderCompare` definition opens that ordering up to arbitrary customization.

### EBusHandlerPolicy Options

The `EBusHandlerPolicy` offers these options:
+ **`Single`** – One handler per address is supported. Uses cover an EBus with a [single handler](ebus-in-depth.md#ebus-in-depth-configuration-single) or an [EBus with addresses and a single handler](ebus-in-depth.md#ebus-in-depth-configuration-addresses-single-handler).
+ **`Multiple`** – Any number of handlers is allowed, and ordering is disregarded. Uses cover [many handlers](ebus-in-depth.md#ebus-in-depth-configuration-many) or an [EBus with addresses and many handlers](ebus-in-depth.md#ebus-in-depth-configuration-addresses-many-handlers).
+ **`MultipleAndOrdered`** – Any number of handlers is allowed, with handlers notified in a set order. The `BusHandlerOrderCompare` definition opens that ordering up to arbitrary customization.

### Implementing a Handler

A handler of an EBus inherits from `AZ::EBus<x>::Handler`. For convenience this was aliased as `ExampleInterfaceBus` in the [previous example](#ebus-usage-and-examples-declaring), so the handler can derive from `ExampleInterfaceBus::Handler`.

```
#include "ExampleInterface.h"

// note: derives from bus handler, rather than directly from ExampleInterface
class MyHandler : protected ExampleInterfaceBus::Handler
{
public:
   void Activate();

protected:
   // Implement the handler interface:
   void DoSomething() override; // note:  Override specified.
   void SomeMessage() override;
   bool ReturnsValue(int x) override;
};
```

Note that a handler isn't connected to an EBus automatically, though it does disconnect on its own, since the `Handler` destructor calls `BusDisconnect`.

To actually attach to the EBus and begin receiving events, your handler has to call `BusConnect()`:

```
void MyHandler::Activate()
{
    // For a single EBus, this would be just BusConnect().
    // For multiple EBuses, you must specify the EBus to connect to:
    ExampleInterfaceBus::Handler::BusConnect();
}
```

`BusConnect()` is safe to call at any moment and from any thread.

When your EBus is addressed, attach to it by handing the EBus ID to `BusConnect()`.

```
// connect to the EBus at address 5.
ExampleAddressBus::Handler::BusConnect(5);
```

### Sending Messages to an EBus

Anybody who can include the header is free to message the EBus at any moment. Building on the earlier example, a totally unrelated class can fire a `DoSomething` call on the EBus:

```
#include "ExampleInterface.h" // Note: You don't need to include MyHandler.h.
...
ExampleInterfaceBus::Broadcast(&ExampleInterfaceBus::Events::DoSomething);
```

EBuses also accept a macro-based syntax. That syntax is on its way out, but you'll still run into it in Lumberyard source code. For the earlier example, the macro form is as follows.

```
#include "ExampleInterface.h"
// Note:  You don't need to include MyHandler.h.
...
EBUS_EVENT(ExampleInterfaceBus, DoSomething);
```

When your EBus is addressed, you can aim events at a specific address ID. Events broadcast globally reach every address.

```
// Broadcasts to ALL HANDLERS on this EBus regardless of address (even if the EBus has addresses)
ExampleAddressBus::Broadcast(&ExampleAddressBus::Events::Test);

// Broadcasts only to handlers connected to address 5.
ExampleAddressBus::Event(5, &ExampleAddressBus::Events::Test);
```

## Retrieving Return Values

When you make a synchronous call, you can also hand in a variable to hold the result:

```
// ALWAYS INITIALIZE YOUR RESULT!!!
// Since there may be nobody connected to the EBus, your result may not be populated.
bool result = false;
ExampleInterfaceBus::BroadcastResult(result, &ExampleInterfaceBus::Events::ReturnsValue, 2);
```

In this case, the `result` variable stays untouched when no handlers are connected to the EBus. When one or more handlers are connected, `operator=()` runs against `result` for each handler.

## Return Values from Multiple Handlers

There are situations where you have to combine the return value of a function across multiple handlers. Imagine you want to poll every handler about whether any of them objects to shutting an application down, and a single true should halt the shutdown. This approach wouldn't be enough:

```
// Counterexample: returnValue contains only the result of the final handler.
bool returnValue = false;
SomeInterfaceBus::BroadcastResult(returnValue, &SomeInterfaceBus::Events::DoesAnyoneObject);
```

Since the EBus runs `operator=` per handler, `returnValue` ends up holding only the last handler's result.

The fix is to build a class that gathers your results by overriding `operator=`. Several built-in types do this, and you can roll your own:

```
#include <AZCore/EBus/Results.h>

...
AZ::EBusAggregateResults<bool> results;
SomeInterfaceBus::BroadcastResult(results, &SomeInterfaceBus::Events::DoesAnyoneObject);

// results now contains a vector of all results from all handlers.

// alternative:
AZ::EBusLogicalResult<bool, AZStd::logical_or<bool>> response(false);
SomeInterfaceBus::BroadcastResult(response, &SomeInterfaceBus::Events::DoesAnyoneObject);

// response now contains each result, using a logical OR operation. So all responses are OR'd with each other.
```

**Note**
More building blocks (arithmetic results, for example) live inside the `results.h` file.

## Asynchronous/Queued Buses

To set up an EBus whose events can be queued and dispatched asynchronously, add this to the EBus declaration:

```
static const bool EnableEventQueue = true;
```

`QueueBroadcast` and `QueueEvent` let you stage events on an EBus so you can flush them afterward from a thread or location you control.

When you reach the right location or thread to flush the queue, call the following:

```
ExampleInterfaceBus::ExecuteQueuedEvents();
```

## Editing Components in the Viewport

### Editing Components in the Viewport

****

| --- |
| This feature is in [preview] release and is subject to change.  |

As you work with components, you can lock one component for editing, which leaves the entity's other attached components off-limits. The benefit is that you won't accidentally edit any of the entity's other attached components. Picture an entity carrying both **Spline** and **Mesh** components: lock the **Spline** component, adjust the spline as needed, then stop editing.

These components support the feature:
+ **[Box Shape](component-shapes.md)**
+ **[OccluderArea](component-occluder-area.md)**
+ **[Portal](component-portal.md)**
+ **[Polygon Prism Shape](component-polygon-prism.md)**
+ **[Spline](component-spline.md)**
+ **[Tube Shape](component-tube-shape.md)**
+ **[VisArea](component-vis-area.md)**

**Topics**
+ [Editing a Single Component in the Viewport](#editing-components-in-viewport)
+ [Editing Multiple Components in the Viewport](#editing-multiple-component-in-the-viewport)

Extending this feature to other components means changing the Lumberyard Editor code. For more information, see the [Programmer's Guide to Component Mode](working-with-component-mode-programmatically.md).

### Editing a Single Component in the Viewport

On components that support the feature, the component gets locked once you edit its properties in the viewport.

**To edit a single component in Component Mode**

1. In Lumberyard Editor, create an entity. See [Creating an Entity](creating-entity.md).

1. In the **Entity Inspector**, choose **Add Component** and select the **Spline** component.
**Example**

An entity with the **Spline** component appears in the viewport.

1. Either double-click the spline in the viewport or, in the **Entity Inspector**, click **Edit**.
**Example**

The manipulator shows up in the viewport and the vertices turn red. Selecting a vertex brings up the manipulator.

Every other component on the entity is dimmed within the **Entity Inspector** and can't be edited.

1. Select a vertex and make changes such as adding, moving, or deleting vertices.

1. When you're finished, either press **Esc** or, on the component in the **Entity Inspector**, click **Done**.

The vertices return to yellow.

### Editing Multiple Components in the Viewport

There are times when Component Mode lets you edit several components at once, which helps when you want to lock one component type for editing. Component Mode allows this in these situations:
+ An entity has dependent components, such as the **Tube Shape** and **Spline** components
+ You select multiple entities that all have the same component that supports Component Mode (such as a **Box Shape**)

**To edit multiple components in Component Mode**

1. In Lumberyard Editor, create an entity. See [Creating an Entity](creating-entity.md).

1. In the **Entity Inspector**, choose **Add Component** and then select components that have this feature. See [supported components](#supported-components-viewport-interaction-model).

1. In the **Entity Inspector**, choose **Edit**. The **Transform** component stays off-limits, but the **Spline** and **Tube Shape** components are active.

1. Make your changes to the component.

1. To switch between components, do one of the following:
   + Select the entity and press **Tab**. The **Entity Inspector** highlights the selected component.
   + In the Lumberyard Editor toolbar menu, choose **Edit** and choose **Edit Next** or **Edit Previous**.
**Example**

The **Transform** component is dimmed, while the **Spline** and **Tube Shape** components remain editable.

The next example shows a radius selected on the **Tube Shape**.

**Note**
The Lumberyard Editor **Edit** menu lists the actions available for whichever component is selected. You're free to reassign shortcuts for everything except the **Save**, **Undo**, and **Redo** actions.

**Example**
For instance, selecting a vertex point on a **Tube Shape** component makes the **Edit** menu display the shortcuts that apply.

## Enabling and Disabling Effect Groups

### Enabling and Disabling Effect Groups

Turning effect groups on and off is done through the **Script Canvas** editor or with Lua scripting.

**To enable or disable effect groups with Script Canvas**

1. In Lumberyard Editor, open your level.

1. In the menu bar, choose **Tools**, **Script Canvas**.

1. In the **Script Canvas** editor, choose **File**, **New Script**.

1. Right-click the canvas, then search for and select these nodes:
   + **On Graph Start**
   + **[Enable Effect Group](enable-effect-group-node.md)** or **[Disable Effect Group](disable-effect-group-node.md)**

1. For your script, do the following:

1. Drag from the **Out** pin on **On Graph Start** to wire it into the **In** pin on the **Enable/Disable Effect Group** node.

1. In the **Group Name** parameter, type the group's file path (for example, `Libs\PostEffectGroups\MyEffectGroup.xml`).

1. Save the script and attach it to an entity that carries the **[Script Canvas](component-script-canvas.md)** component.

1. Close the **Script Canvas** editor.

**Note**
You can also enable or disable an effect group by hand in Lumberyard Editor, running the Lua functions from the **Console** window. Mark each Lua command by putting the # character in front of it.

## Setting Effect Strength Based on Camera Distance

### Setting Effect Strength Based on Camera Distance

Tying an effect's strength to how far the camera sits from the entity is handled through the **fadeDistance** attribute.

Here is what an opening XML tag carrying the **fadeDistance** attribute looks like:

```
<PostEffectGroup priority="1" fadeDistance="20">
```

**fadeDistance** – Governs how strongly the effects come through depending on how far away the camera is from the entity.
+ The effects are overridden completely whenever the camera sits exactly where the entity is.
+ A camera closer to the entity than the fade distance receives a blended result.
+ Once the camera reaches or passes the fade distance, the effects fall back to the lower-priority values.

### Script Canvas Editor

Applying this effect group at the chosen position every frame requires a script. The **[Apply Effect Group At Position](apply-effect-group-at-position-node.md)** node covers the details.

**Example**
In this script, the entity's position is fed through **Get World Translation** into the **Apply Effect Group At Position** node, which then drives the effect group onto that location.

(Figure: Use the Apply Effect Group At Position node in the Script Canvas editor.)

### Lua

From Lua, switch an effect group on by first setting the position where it should apply, using this function:

```
local pos = TransformBus.Event.GetWorldTranslation(EntityId) PostEffects.ApplyEffectGroupAtPosition("example.xml", pos)
```

**Note**
While the effect group stays enabled, invoke this function exactly one time each frame. Calling it more than once within the same frame stacks the strength, behaving as though every call contributed the effect from a separate entity.

## Disabling and Enabling Components on Entities

### Disabling and Enabling Components on Entities

Once components have been added to entities, you're free to switch them off and on whenever it suits you. That makes it easier to observe how different components interact with the entity. Say you build an entity and give it the **Area Light**, **Environment Probe**, and **Point Light** components — you can then watch how those various light components play against the entity.

Turn off whichever components you don't need and bring them back later. A disabled component is read only: it neither activates, raises warnings, nor ships with game data.

**To disable and enable components**

1. From the **Entity Outliner**, pick the entity you want.

1. Over in the **Entity Inspector**, beneath **Add Component**, right-click the component tied to the entity.

1. Pick **Disable component** to switch the component off.
(Figure: You can disable a component on an entity.)

A disabled component shows up dimmed and striped.
(Figure: component disabled)

1. Bring a disabled component back by right-clicking it and picking **Enable component**.
(Figure: You can re-enable a disabled component.)

## Enabling Viewport Interaction Model

### Enabling Viewport Interaction Model

Out of the box, the editor ships with the Viewport Interaction Model turned off. You switch it on from the **Global Preferences** window.

**To enable the Viewport Interaction Model**

1. From Lumberyard Editor, follow **Edit**, **Editor Settings**, **Global Preferences** to bring up the **Preferences** window.

1. Tick **Enable New Viewport Interaction Model (EXPERIMENTAL)**.

1. Relaunch Lumberyard Editor.

1. Open a level, then in the **Asset Browser** select two assets and drag them into the viewport.

1. Click an entity inside the viewport. A manipulator shows up on it, and the entity becomes locked for editing. Clicking a different entity in the viewport leaves the first one still selected.

The shortcuts below apply to whichever entity is selected.
****
[See the AWS documentation website for more details](enabling-viewport-interaction-model.html)

## Environment Lighting

### Environment Lighting

To deliver global illumination and environment lighting, Lumberyard relies on physically based lighting and shading models.

For the Light entity and Environment Probe entity used in environment lighting, refer to [Light Entities](entities-entity-light.html).

To learn how the Time of Day Editor mimics the shifting light cast as the sun travels across the sky, see [Creating Time of Day Sky Effects](sky-tod-intro.md).

**Topics**
+ [Illuminance and Auto Exposure Key](enviro-lighting-luminance-scene-key.md)
+ [HDR Settings](enviro-lighting-hdr-tone-mapping.md)
+ [Global Environment Lighting](enviro-lighting-global.md)
+ [Local Environment Lighting](enviro-lighting-local.md)

## Local Environment Lighting

### Local Environment Lighting

****

| --- |
| This topic references tools and features that are [legacy](ly-glos-chap.html#legacy). If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem](gems-system-cryentity-removal-gem.html) using the [Project Configurator](configurator-intro.html) or the [command line](lmbr-exe.html). To learn more about legacy features, see the [Lumberyard Legacy Reference](lumberyard-legacy.pdf). |

Local lighting in Lumberyard comes from local environment probes and the cubemaps they generate. These local cubemaps exist to light tighter areas with greater precision, making sure every part of your level gets accurate lighting that the global cubemap might miss. Within its set radius a local probe is automatically ranked above the global probe, and its results are layered on top of the global probe's. For more on global probes, see [Global Environment Lighting](enviro-lighting-global.md).

As you position environment probes throughout a level, mind the way probes are layered and ordered as you move from global to local probes.

**To generate a local cubemap**

1. From the **Rollup Bar**, under **Objects**, choose **Misc**, **EnvironmentProbe**.

1. Click to drop the probe into your level.

1. Under **EnvironmentProbe Params**, keep **cubemap_resolution** at 256, the default, which performs best.

1. Tick the **preview_cubemap** check box so the cubemap shows in your level.

1. Under **EnvironmentProbe Params** and under **EnvironmentProbe Properties**, set property values for the look you want. The table in [Global Environment Lighting](enviro-lighting-global.md) describes these properties.

1. Choose **Generate Cubemap**.

Lumberyard writes three textures into **textures\cubemaps*your_level*** — a diffuse map, a specular map, and the source `.tif` file.

1. Verify the cubemap by building a smooth, reflective sphere entity and placing it close to the probe. A surface that doesn't match its surroundings means the cubemap needs regenerating.

1. Choose **Generate Cubemap** once more. This folds in object reflections from the first generated cubemap for extra realism.

1. Hide the sphere entity by ticking its **HiddenInGame** check box, located under **Entity Params** in the **Rollup Bar**.
