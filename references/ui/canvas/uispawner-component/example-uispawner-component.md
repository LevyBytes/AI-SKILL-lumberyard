# UISpawner Component: UISpawner Component, Example UISpawner Component, UISpawner Component Properties, EBus Request Bus Interface, Spawn

<a id="source-uispawner-component"></a> <a id="source-uispawner-component-1"></a> <a id="source-example-uispawner-component"></a> <a id="source-uispawner-component-properties"></a> <a id="source-ebus-request-bus-interface"></a> <a id="source-spawn"></a>

The **UISpawner** component spawns a runtime dynamic [slice](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-working-slices.md) (`*.dynamicslice`) at an entity's position, optionally shifted by an offset. Paired with scripting, it lets you spawn any dynamic slice whenever you like and produce several instances of the same dynamic slice.

**Contents**
+ [Example UISpawner Component](example-uispawner-component.md)
+ [UISpawner Component Properties](example-uispawner-component.md)
+ [EBus Request Bus Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-spawner.md#ui-editor-components-spawner-ebus)
  + [Spawn](example-uispawner-component.md#source-spawn)
  + [SpawnRelative](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-spawner.md#ui-editor-components-spawner-ebus-spawnrelative)
  + [SpawnViewport](spawn-relative.md)
  + [SpawnSlice](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-spawner.md#ui-editor-components-spawner-ebus-spawnslice)
  + [SpawnSliceRelative](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-spawner.md#ui-editor-components-spawner-ebus-spawnslicerelative)
  + [SpawnSliceViewport](spawn-relative.md)
+ [EBus Notification Bus Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-spawner.md#ui-editor-components-spawner-notification-bus)
  + [OnSpawnBegin](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-spawner.md#ui-editor-components-spawner-notification-bus-onspawnbegin)
  + [OnSpawnEnd](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-spawner.md#ui-editor-components-spawner-notification-bus-onspawnend)
  + [OnEntitySpawned](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-spawner.md#ui-editor-components-spawner-notification-bus-onentityspawned)
  + [OnEntitiesSpawned](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-spawner.md#ui-editor-components-spawner-notification-bus-onentitiesspawned)
  + [OnTopLevelEntitiesSpawned](on-spawn-end.md)
  + [OnSpawnFailed](on-spawn-end.md)

### Example UISpawner Component

Samples Project ships a canvas built around the **UISpawner** component. See [Samples Project](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-project-samples.md) for details.

**To view an example canvas with a UISpawner component**

1. In Samples Project, choose **File**, **Open**, **UI**, **UiFeatures**.

1. Press **Ctrl+G** to launch the game.

1. Choose **Components**, **Dynamic Components**, **Spawner**. One example is a simple button spawner; another is a more involved radio button spawner.

1. Press **Esc** to leave the game.

The example canvases are also viewable in the **UI Editor**.

**To view the canvases**

1. From Lumberyard Editor, choose **Tools**, **UI Editor**.

1. Browse to the `lumberyard_version\dev\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Spawner` directory.

1. Pick a file and click **Open**.

### UISpawner Component Properties

These are the properties on the **UISpawner** component:

****Dynamic Slice****
Pick the slice asset that gets spawned.

****Spawn on Activate****
When ticked, the chosen slice spawns the moment the component activates.

### EBus Request Bus Interface

The request functions below, used through the **UiSpawnerBus** EBus interface, let this component talk to the rest of your game's components.

For more on the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

### Spawn

Spawns the UI slice named on the component at the entity's position.

**Parameters**
None

**Return**
The slice instantiation ticket for this spawn.

**Scriptable**
Yes
