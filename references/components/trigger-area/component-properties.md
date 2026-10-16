# Trigger Area

<a id="source-trigger-area-ui-canvas-asset-ref-ui-canvas-proxy-ref-vertex-containers-"></a> <a id="source-overview"></a> <a id="source-trigger-area"></a> <a id="source-trigger-area-1"></a> <a id="source-trigger-area-component-properties"></a> <a id="source-ebus-request-bus-interface"></a> <a id="source-addrequiredtag"></a>

The **Trigger Area** component delivers general-purpose triggering services, taking [Shape](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-shapes.md) components as its bounds.

**To add a trigger component**

1.  Make a new entity, or add the **Trigger Area** component onto an existing one.

1.  Within the Entity Inspector, click **Add Component**, then pick **Trigger Area**.

Entity Inspector then shows the message, "This component is missing a required component service and has been disabled.

1. Click **Add Required Component**, then click whichever of the shape components shows up.

Whichever shape component you pick sets the boundaries for the trigger.

1. To alter your shape component's boundaries, just delete the current shape component and add a different one in its place.

**Note**
The **Trigger Area** component will not function with the PhysX system.

### Trigger Area Component Properties

These are the properties of the **Trigger Area** component:Network Bindable

Components that are network bindable get synchronized across the network.

**Bind To Network**
When selected, synchronizes the component across the network.Activation

**Trigger once**
When selected, the trigger shuts off after its first trigger event.

**Activated by**
Choose whether the trigger fires for **All entities**, letting any entity set off the area, or for **Specific Entities**, which lets you name particular entities.Tag filters

**RequiredTags**
The tags an entity must carry in order to trigger this area.

**ExcludedTags**
The tags that keep an entity from triggering this area.

### EBus Request Bus Interface

The request functions below pair with the EBus interface so your game's other components can communicate.

For more on working with the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

### AddRequiredTag

Adds a required tag to this component's activation filtering criteria. The trigger is reevaluated as a result, and any entities inside that no longer meet the tag criteria are ejected.

**Parameters**
const `Tag&`
`requiredTag` – *Tag to be added*

**Return**
None

**Scriptable**
Yes
