# Synchronizing Animation Graphs Example

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

### Synchronizing Animation Graphs: Example

Synchronized animation graphs let you coordinate animation across actors. One actor's animation, for example, might set off an animation in a second actor. A single animation graph can serve as the primary graph with several secondary graphs hanging off it. By the same token, one animation graph can be at once a secondary graph for one graph and a primary graph for another.

This topic lays out the principal steps for bringing a pair of animation graphs into sync:

1. Attach the necessary components, the Anim Graph component among them, to whichever entities you're synchronizing.

1. Through Animation Editor, build a motion set plus one or more animation graphs.

1. Give the secondary graph a parameter for catching the change event coming from the primary graph.

1. Give the primary graph a parameter of its own.

1. Drop a servant parameter action onto the primary graph to push change events out to the secondary graph.

1. Tie the graphs together using Lumberyard's [Event Bus (EBus)](ebus-intro.md) system along with Lua script.

**Note**
For more on synchronizing animation among separate clients over the network, see [Synchronizing Animations Across a Network](network-synchronizing-animation.md).

An example here demonstrates this graph synchronization using a pair of actors: a robot ("Jack") and a gun. With sync mode on, pressing the keyboard to fire makes the robot perform a firing motion while the gun fires. With sync mode off, the robot still performs the firing motion, but the gun stays silent.

![[The example game scene.]](char-animation-editor-sync-graph-1.png)

The robot runs a `syncFeature_Jack` animation graph while the gun runs a `syncFeature_Gun` graph. Here the robot graph is the primary and the gun graph is the secondary.

While sync mode is on, the gun fires in time with the robot. As the robot fires, the primary graph's `shoot` parameter state is picked up by the secondary graph's `gunTrigger` parameter. That secondary graph, bound to the gun, catches the change event for the parameter and discharges the weapon.

### 1. Add Required Components

To begin, attach the necessary components to the entities you want synchronized. The robot and gun components the example's entities rely on are detailed in the sections below.

### Robot Entity Components

These components belong to the robot entity:
+ **Transform**
+ **Actor**
+ **Anim Graph**
+ **Input**
+ **Lua Script**

The image below shows how the robot entity's components are configured in the Entity Inspector.

![[The components for the robot entity.]](char-animation-editor-sync-graph-robot-components.png)

### Gun Entity Components

These components belong to the gun entity:
+ **Transform**
+ **Actor**
+ **Lua Script**
+ **Anim Graph**
+ **Input**

The image below shows how the gun entity's components are configured in the Entity Inspector.

![[The components for the gun entity in Entity Inspector.]](char-animation-editor-sync-graph-gun-components.png)

### 2. Create a Motion Set and Animation Graphs

Once your entities and components are in place, build a motion set together with two animation graphs. The motion set supplies the motions your graphs draw on, while the pair of secondary and primary graphs handle animating the entities and keeping them in sync.

**To create a motion set and two animation graphs**

1. Create a motion set. For information about creating a motion set, see [Getting Started with the Animation Editor](animation-editor-quick-start.md). This example's **MotionSet0** contains the motions `gunshootanimation`, `jack_shoot`, and `jack_idle`.
![[Example motion set.]](char-animation-editor-sync-graph-2.png)

1. Create a secondary animation graph. For information about creating a secondary animation graph, see [Getting Started with the Animation Editor](animation-editor-quick-start.md). The primary graph is what governs the behavior of whatever entities a secondary graph drives.

In this walkthrough, the `syncFeature_Gun` secondary graph carries a **BindPose0** node alongside a **Motion0** node. The `gunshootanimation` motion sits inside that **Motion0** node.
![[Motion node with associated animation.]](char-animation-editor-sync-graph-3.png)

1. Create a primary graph. From the primary graph, control events travel outward to the secondary graph.

Here the `syncFeature_Jack` primary animation graph carries a **Motion1** node and a **Motion0** node. The `jack_idle` motion sits in the **Motion1** node, and the `jack_shoot` motion sits in the **Motion0** node.
![[Motion node with associated idle motion.]](char-animation-editor-sync-graph-4.png)
![[Motion node with associated animation.]](char-animation-editor-sync-graph-5.png)

### 3. Add a Parameter to the Secondary Graph

Now you're set to add a parameter to the secondary graph for receiving the parameter change event from the primary graph. With the parameter added, attach parameter conditions that dictate the point at which one motion gives way to the next.

**To add a parameter to the secondary graph to receive the change event from the primary graph**

1. On the **Parameters** tab for the secondary animation graph, click the plus (**+**) icon, and choose **Add parameter**.
![[Choose Add parameter in Animation Editor.]](char-animation-editor-sync-graph-6.png)

1. In the **Create Parameter** dialog box, for **Value type**, choose the data type that you want to use for the parameter. This example uses the **Boolean (checkbox)** value type because the gun trigger is either on or off.
![[Choose a value type for the parameter.]](char-animation-editor-sync-graph-7.png)

1. For **Name**, enter a name for the parameter. This example uses `gunTrigger`.
![[Enter a parameter name.]](char-animation-editor-sync-graph-8.png)

1. Click **Create**. The **Parameters** list shows the parameter that you created.
![[Parameter added to the animation graph.]](char-animation-editor-sync-graph-9.png)

### Add Parameter Conditions to the Secondary Graph

Here you place parameter conditions on the transition lines that dictate when the animation switches. For this example, the conditions track whether the gun trigger has been pulled.

**To add parameter conditions to the secondary graph**

1. Click the transition line from the **BindPose0** node to the **Motion0** node. Then, in the **Attributes** pane, click **Add condition**, and choose **Parameter Condition**.
![[Select the transition line to add a parameter condition.]](char-animation-editor-sync-graph-10.png)

1. Click **Select parameter**.
![[Click Select parameter.]](char-animation-editor-sync-graph-11.png)

1. In the **Parameter Selection Window**, choose the parameter that you just created, and click **OK**.
![[Choose a parameter for the parameter condition.]](char-animation-editor-sync-graph-12.png)

Over in the **Attributes** pane, a **Parameter Condition** section now lists the parameter you added. A small round node on the transition line marks that the line carries a parameter condition.
![[Small round node indicating a parameter condition.]](char-animation-editor-sync-graph-13.png)

1. For **Test Function**, use the default value of **param > testValue**. In this example, this means that if the trigger receives a value greater than 0, the gun fires.
![[Specifying a test function for the parameter condition.]](char-animation-editor-sync-graph-14.png)

1. For **Test Value**, keep the default value of 0.0.

1. Click the transition line from the **Motion0** node to the **BindPose0** node. Then, in the **Attributes** pane, click **Add condition**, and choose **Parameter Condition**.
![[Select the opposite transition line to add another parameter condition.]](char-animation-editor-sync-graph-15.png)

1. Click **Select parameter**.

1. In the **Parameter Selection Window**, choose the parameter that you are using. The example uses the `gunTrigger` parameter.

1. For **Test Function**, use the default value of **param == testValue**. In this example, this means that if the trigger value is equal to zero, the motion transitions back to idle, and the gun no longer fires.

1. For **Test Value**, keep the default value of 0.0.

With that, the secondary animation graph stands ready to take in signals from the primary graph.

### 4. Add a Parameter and Parameter Conditions to the Primary Graph

Adding a parameter and its parameter conditions to the primary graph mirrors what you did on the secondary graph. On top of that, though, you also attach secondary ("servant") parameter actions to the primary graph. Those actions tell the secondary graph to echo the primary graph's animations.

**To add a parameter to the primary graph**

1. On the **Parameters** tab, click the plus (**+**) icon, and choose **Add parameter**.
![[Adding a parameter to the primary graph.]](char-animation-editor-sync-graph-16.png)

1. In the **Create Parameter** dialog box, for **Value type**, choose the data type that you want to use for the parameter. This example uses the **Boolean (checkbox)** value type because the gun trigger is either on or off.
![[Choosing a value type for the parameter.]](char-animation-editor-sync-graph-17.png)

1. For **Name**, enter a name for the parameter. This example uses `shoot`.
![[Enter a name for the parameter for the primary graph.]](char-animation-editor-sync-graph-18.png)

1. Click **Create**.

### Add Parameter Conditions to the Primary Graph

You now place parameter conditions on the primary graph's transition lines, just as you did over on the secondary graph.

**To add parameter conditions to the primary graph**

1. Click the transition line from the **Motion1** node to the **Motion0** node. Then, in the **Attributes** pane, click **Add condition**, and choose **Parameter Condition**.
![[Click the transition line to add a parameter condition.]](char-animation-editor-sync-graph-19.png)

1. Click **Select parameter**.

1. In the **Parameter Selection Window**, choose the parameter that you just created. This example uses `shoot`.
![[Choose a parameter for the parameter condition.]](char-animation-editor-sync-graph-20.png)

1. For **Test Function**, use the default value of **param > testValue**.

1. For **Test Value**, use the default value of **0.0**.

1. Click the transition line from the **Motion0** node to the **Motion1** node. Then, in the **Attributes** pane, click **Add condition**, and choose **Parameter Condition**.
![[Add a parameter condition to the other transition line.]](char-animation-editor-sync-graph-21.png)

1. Click **Select parameter**.

1. In the **Parameter Selection Window**, choose the parameter that you are using. The example uses `shoot`.

1. For **Test Function**, use the default value of **param == testValue**.

1. For **Test Value**, use the default value of **0.0**.

### 5. Add Servant Parameter Actions to the Primary Graph

You're now set to attach secondary ("servant") parameter actions onto the primary graph. To keep the two graphs in sync, a script makes use of these actions.

**To add a servant parameter action to the primary graph**

1. In Animation Editor, click to select the first transition line again. This example selects the line from the `jack_idle` node **Motion1** to the `jack_shoot` node **Motion0**.
![[Click the transition line to add a servant parameter action.]](char-animation-editor-sync-graph-22.png)

1. In the **Attributes** pane for the primary graph, click **Add action**, **Servant Parameter Action**.
![[Click Add action, Servant Parameter Action.]](char-animation-editor-sync-graph-23.png)

1. For **Servant Parameter Action**, in the **Trigger Mode** box, keep the default **On Enter**. **On Enter** specifies that the action is triggered when the state or transition is entered.
![[Use On Enter for Trigger Mode.]](char-animation-editor-sync-graph-24.png)

1. In the **Servant anim graph** box, click **Browse** (**...**) and choose the secondary animation graph that has the parameter that you want to use. This example chooses a secondary animation graph called **syncFeature_Gun**.

1. Click **Select parameter** to choose a parameter from the secondary animation graph that you just chose. This example chooses the **gunTrigger** parameter.
![[Click Select parameter.]](char-animation-editor-sync-graph-25.png)
![[Choose a parameter for the servant parameter action.]](char-animation-editor-sync-graph-12.png)

A small square node on the transition line marks that the line carries a parameter action. The small round node beside it stands for the parameter condition you set up earlier.
![[Small square node indicating a parameter action.]](char-animation-editor-sync-graph-26.png)

1. For **Trigger value**, specify the value to emit when the action is triggered. Because **Trigger value** is treated as a single float, you can use it for float, Boolean, and integer parameters. This example specifies `1.0`, which is the value when the gun fires.
![[Specify a trigger value.]](char-animation-editor-sync-graph-27.png)

1. Click the line from **Motion0** to **Motion1** and repeat the steps to add a servant parameter action to the remaining transition line.

1. In the **Trigger value** box, specify a different value. The example specifies a trigger value of `0.0`, which is the value when the gun is idle.

With the animation graphs now in place, you can move on to the next steps: capturing user input and authoring Lua scripts that synchronize the graphs.

### 6. Synchronize the Primary and Secondary Graphs

Bringing the primary and secondary graphs into sync breaks down into these steps:

1. Getting keyboard input from the player.

1. Placing a Lua script component and Lua script on the secondary entity.

1. Placing a Lua script component and Lua script on the primary entity.

The Lua scripts keep the two graphs synchronized by handling animation graph events within Lumberyard's [Event Bus (EBus)](ebus-intro.md) system.

### Getting Input from the Player

For this example, the keyboard inputs (keystrokes) below from the user govern the sync state of the primary and secondary graphs along with the firing of the gun. The actual value passed into the input system and on to Lua script is the Event Value Multiplier.

****

| Keystroke | Description | Event Value Multiplier |
| --- | --- | --- |
| 1 | Turns on sync mode. | 1 |
| 2 | Turns off sync mode (off by default). | -1 |
| S | Fires the gun. | 1 |
| D | Stops the gun from firing. | -1 |

For capturing these inputs, the example attaches [Input](component-input.md) components to both the robot entity and the gun entity.

Working with the Input component requires that you turn on the [Input Management Framework](gems-system-gem-input.md) gem along with the [Starting Point Input](gems-system-starting-point-input.md) gem for your project. The Input Management Framework turns input into gameplay events you define yourself. The Starting Point Input gem reads hardware input and produces input events from it, among them `pressed`, `released`, and `held`.

Every Input component points to an `.inputbindings` file. An `.inputbindings` file ties a collection of inputs to an event, and those inputs may originate from a mouse, keyboard, game controller, and the like. Lumberyard Editor's **Input Bindings Editor** lets you author an input bindings file. For more information, see [Working with the Input Component](working-with-the-input-component.md).

**Getting Keyboard Input to Control Graph Synchronization**
In this example, an Input component sits on the gun entity. That Input component relies on a `synctest.inputbindings` asset to map keyboard inputs **1** and **2** onto the `SyncControl` event. The `SyncControl` event governs the sync mode, which decides whether the gun fires alongside the robot.

The image below presents the matching input bindings within the **Input Bindings Editor**.

![[Sample input bindings asset for sync control in the Input Bindings Editor.]](char-animation-editor-sync-graph-28.png)

**Getting Keyboard Input to Control Shooting**
The robot's Input component relies on a `syncgun.inputbindings` asset to map keyboard inputs **S** and **D** onto the `ShootControl` event. The `ShootControl` event governs the firing of the gun.

The image below presents the matching input bindings within the **Input Bindings Editor**.

![[Sample input bindings asset for shoot control in the Input Bindings Editor.]](char-animation-editor-sync-graph-29.png)

### Using a Script on the Secondary Graph to Toggle Synchronization

Lua Script components ride on both the primary (robot) and secondary (gun) entities in this example. The primary entity's script governs the firing of the gun, while the secondary entity's script governs the sync mode. Adding a Lua script to an entity means attaching a [Lua Script component](lua-scripting-intro-add-script-to-component.md) to the entity and then binding the script to that component.

The gun entity's Lua script takes in the keyboard input that toggles the sync mode. To bring the secondary graph into sync with the primary graph, the script calls on the `SyncAnimGraph` EBus event. In the example below, `self.entityId` points to the secondary entity (the gun), while `self.Properties.PrimaryEntity` points to the robot.

```
AnimGraphComponentRequestBus.Event.SyncAnimGraph(self.entityId,self.Properties.PrimaryEntity);
```

To break the secondary graph's sync with the primary graph, that same script calls on the `DesyncAnimGraph` EBus event.

```
AnimGraphComponentRequestBus.Event.DesyncAnimGraph(self.entityId,self.Properties.PrimaryEntity);
```

The complete script demonstrates how the `SyncAnimGraph` and `DesyncAnimGraph` methods respond to the `SyncControl` input event.

```
-- syncSample.lua
local syncSample =
{
	Properties =
    {
		PrimaryEntity = { default = EntityId() }
	},
}

function syncSample:OnActivate()
    self.SyncControlInputBusId = InputEventNotificationId("SyncControl");
    self.SyncControlInputBus = InputEventNotificationBus.Connect(self, self.SyncControlInputBusId);
    self.ShootControlInputBusId = InputEventNotificationId("ShootControl");
    self.ShootControlInputBus = InputEventNotificationBus.Connect(self, self.ShootControlInputBusId);
	self.SyncControl = false;
	self.Shooting = false;
end

function syncSample:HandleSyncControl(floatValue)
	if (floatValue > 0 and self.SyncControl == false ) then
		AnimGraphComponentRequestBus.Event.SyncAnimGraph(self.entityId, self.Properties.PrimaryEntity);
		self.SyncControl = true;
	elseif(floatValue < 0 and self.SyncControl == true ) then
		AnimGraphComponentRequestBus.Event.DesyncAnimGraph(self.entityId, self.Properties.PrimaryEntity);
		self.SyncControl = false;
	end
end

function syncSample:HandleInput(floatValue)
	if (InputEventNotificationBus.GetCurrentBusId() == self.SyncControlInputBusId) then
		self:HandleSyncControl(floatValue);
	end
end

function syncSample:OnPressed(floatValue)
	self:HandleInput(floatValue);
end

function syncSample:OnHeld(floatValue)
    self:HandleInput(floatValue);
end

return syncSample;
```

### Using Script on the Primary Graph to Control Shooting

The example's Lua script on the primary entity (the robot) catches the keyboard input that toggles the gun's firing. The robot entity's animation graph uses the **Boolean (checkbox)** type for its `shoot` parameter. When the gun fires, `shoot` is true. Since `shoot` is a named Boolean parameter, the primary entity's Lua script reaches for the `SetNamedParameterBool` function on the `AnimGraphComponentBus`.

The complete script demonstrates how the `SetNamedParameterBool` function toggles the shooting status.

```
-- syncGun.lua
local syncGun =
{
}

function syncGun:OnActivate()
    self.ShootControlInputBusId = InputEventNotificationId("ShootControl");
    self.ShootControlInputBus = InputEventNotificationBus.Connect(self, self.ShootControlInputBusId);
	self.Shooting = false;
end

function syncGun:HandleShootControl(floatValue)
	if (floatValue > 0 and self.Shooting == false ) then
		AnimGraphComponentRequestBus.Event.SetNamedParameterBool(self.entityId, "shoot", true);
		self.Shooting = true;
	elseif(floatValue < 0 and self.Shooting == true ) then
		AnimGraphComponentRequestBus.Event.SetNamedParameterBool(self.entityId, "shoot", false);
		self.Shooting = false;
	end
end

function syncGun:HandleInput(floatValue)
	if (InputEventNotificationBus.GetCurrentBusId() == self.ShootControlInputBusId) then
		self:HandleShootControl(floatValue);
	end
end

function syncGun:OnPressed(floatValue)
	self:HandleInput(floatValue);
end

function syncGun:OnHeld(floatValue)
    self:HandleInput(floatValue);
end

return syncGun;
```

### The Example in Action

The animated image below captures the finished example running with sync mode switched off. The robot fires while the gun stays quiet.

![[Sync mode off]](char-animation-editor-sync-graph-example-sync-off.gif)

The animated image below captures the example with sync mode switched on. Now the gun fires whenever the robot fires.

![[Sync mode on]](char-animation-editor-sync-graph-example-sync-on.gif)
