# Create Content Patches With Lumberyard, Creating Multiple Asset Bundles, Az Event

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Create content patches with Lumberyard; Creating Multiple Asset Bundles; AZ::Event.

## Create content patches with Lumberyard

### Create content patches with Lumberyard

****

| --- |
| This tutorial has fallen out of date for the new Starter Game project that shipped with Lumberyard 1.25. We're working to revise it and provide better, more comprehensive instructions.  |

This tutorial demonstrates a bundling process built to simulate a patch update onto existing content. In it, you create a set of bundles that stands in for a content patch: the patch itself, plus a new version of the software meant to be distributed with the patch already in place. Whatever shifted since that first set of bundles went out is all the update bundle carries. This topic covers:
+ Repointing an asset reference at a new asset that wasn't bundled previously.
+ Creating an updated asset bundle carrying only updated or new assets.
+ Running the new release build against the new bundles.

### Prerequisites

To work through this tutorial, you should already have completed the [Build and bundle assets for release in Lumberyard](asset-bundler-tutorial-release.md) and [Creating Multiple Asset Bundles](asset-bundler-tutorial-multiple-bundles.md) tutorials. You should have:
+ A bundled release of Starter Game located at `%USERPROFILE%\StarterGameRelease`
+ The `startergame_pc.assetlist` file used to generate the starter game content bundle.
+ The `dlc_level2.seed` seed list file used to generate the asset list for the level content bundle.
+ The `dlc_level2_pc.assetlist` file used to generate the additional level content bundle.

### Add a gem and modify the level

For this tutorial, you'll modify the `level2` level created in the previous one. You'll also bring a new asset-only gem into the Starter Game project, to show how to update auxiliary content on top of pushing direct changes into a bundle.

1. Open the Project Configurator, confirm that the Starter Game is selected, and choose **Enable Gems**.
![[Selecting the 'Enable Gems' button for the Starter Game in Project Configurator.]]

1. In the search bar, search for the term *primitive*. The **Primitive Assets** gem should turn up in the results list. Tick its checkbox so the Starter Game picks it up, then choose **Save**.
![[Searching for 'primitive', then selecting the 'Primitive Assets' gem, followed by a 'Save' action.]]
**Note**
Since **Primitive Assets** is an asset-only gem, no recompilation of your game's code is called for. Had you brought in a gem with a code component instead, your game's **profile** and **release** builds would both need rebuilding, and you'd ship the fresh binaries alongside the patch. See the [Build and bundle assets for release in Lumberyard](asset-bundler-tutorial-release.md) for build instructions and where the release binaries need to be located.

1. Open the Lumberyard Editor, then open the `level2` you created in the [previous tutorial.](asset-bundler-tutorial-multiple-bundles.md)

1. Add a new entity to the level and assign it the `_box_1x1.fbx` mesh.

1. Somewhere within the frustum of the camera, right-click in the viewport and choose **Create entity**.

1. In the Asset Browser, search for `_box_1x1.fbx`.

1. Drag the `_box_1x1.fbx` mesh onto the entity you just created in the level.

If you'd like a visual refresher on the editor UI for these steps, see [Creating Multiple Asset Bundles](asset-bundler-tutorial-multiple-bundles.md).

1. Save the level through **File** > **Save** (Ctrl-S) on the main menu.

1. Export the level through **Game** > **Export to engine** (Ctrl-E) on the main menu.

1. Close the Lumberyard Editor.

### Recreate the project bundles

In this step you'll version your old asset lists, generate fresh asset lists reflecting the level changes, and create two content packs: one to hand existing copies of the game as a patch, and one for directly downloading the latest version.

**Note**
For the bulk of game updates, only your game assets' content changes. When you step up to a new Lumberyard version and push an update, regenerate all of the existing content — engine assets and auxiliary content included — to make sure it's all properly updated.

1. Open a console and move to the Lumberyard root directory at `lumberyard_dir\dev`.

1. Tack a version identifier onto the existing `dlc_level2_all_pc.assetlist` asset list:

```
   move dlc_level2_all_pc.assetlist dlc_level2_v1_all_pc.assetlist
   ```

1. Generate a new asset list `dlc_level2_v2_all_pc.assetlist` out of the `dlc_level2.seed` file:

```
   Bin64vc141\AssetBundlerBatch.exe assetLists --seedListFile dlc_level2.seed --assetListFile dlc_level2_v2_all.assetlist
   ```
**Note**
There's no need to touch the `dlc_level2.seed` file here, since only the level's dependencies have changed — nothing about the asset itself that serves as the seed.

1. Compute the *delta* of the assets across the v1 and v2 contents. Taking a delta captures everything that changed between the two versions and turns it into a patch:

```
   Bin64vc141\AssetBundlerBatch.exe compare --comparisonType delta ^
       --firstAssetFile dlc_level2_v1_all_pc.assetlist ^
       --secondAssetFile dlc_level2_v2_all_pc.assetlist ^
       --output dlc_level2_v1_to_v2_patch.assetlist
   ```

1. Strip the starter game and engine assets out of `dlc_level2_v2_all_pc.assetlist` and generate a new asset list holding only the latest required `level2` assets:

```
   Bin64vc141\AssetBundlerBatch.exe compare --comparisonType complement ^
       --firstAssetFile startergame_pc.assetlist ^
       --secondAssetFile dlc_level2_v2_all_pc.assetlist ^
       --output dlc_level2_v2.assetlist
   Bin64vc141\AssetBundlerBatch.exe compare --comparisonType complement ^
       --firstAssetFile engine_pc.assetlist ^
       --secondAssetFile dlc_level2_v2_pc.assetlist ^
       --output dlc_level2_v2.assetlist ^
       --allowOverwrites
   ```

1. Build two new bundles, one for the patch and one for the new full distribution:

```
   Bin64vc141\AssetBundlerBatch.exe bundles --assetListFile dlc_level2_v1_to_v2_patch.assetlist --outputBundlePath dlc_level2_v1_to_v2_patch.pak
   Bin64vc141\AssetBundlerBatch.exe bundles --assetListFile dlc_level2_v2_pc.assetlist --outputBundlePath dlc_level2_v2.pak
   ```
**Important**
Hold off on copying either file into the release folder just yet. The next section covers testing each bundle to confirm it carries the correct content and loads as expected.

### Simulate user scenarios

Now you're set to act out two scenarios: players who hold v1 of your game but upgrade to v2, and players who download v2 for the first time.

### Simulate the v1 to v2 patch experience

1. Open a console and move to the Lumberyard root directory.

1. Copy the content patch into your release:

```
   copy dlc_level2_v1_to_v2_patch_pc.pak %USERPROFILE%\StarterGameRelease\startergame
   ```

1. Launch the starter game and check whether the new 1x1 box shows up in the level2 scene.

```
   %USERPROFILE%\StarterGameRelease\release\StarterGameLauncher.exe +map level2
   ```

When the content patch applies successfully, the scene you see should resemble the following:
![[A static scene displaying a boulder and an untextured 1x1 box.]]

### Simulate the v2 download experience

1. Delete the content patch and v1 data out of your game release:

```
   del %USERPROFILE%\StarterGameRelease\startergame\dlc_level2_v1_to_v2_patch_pc.pak
   del %USERPROFILE%\StarterGameRelease\startergame\dlc_level2_pc.pak
   ```

1. Copy the level2 v2 content into the release:

```
   copy dlc_level2_v2_pc.pak %USERPROFILE%\StarterGameRelease\startergame
   ```

1. Launch the starter game and check whether the new 1x1 box shows up in the level2 scene.

```
   %USERPROFILE%\StarterGameRelease\release\StarterGameLauncher.exe +map level2
   ```

### Conclusion

You've now learned how to generate a content patch and apply it to a game that's already out. With that, here are the general steps for distributing extra content and patches for your Lumberyard game:
+ With your newly created or updated content serving as the seed, generate a complete asset list.
+ Run a *complement* of that list against the original game and engine assets, so only what your new content actually needs survives.
+ Patching content that's already out there means running a *delta* between the patch's asset list and the list for whatever the patch sits on top of.

## Creating Multiple Asset Bundles

### Creating Multiple Asset Bundles

****

| --- |
| This walkthrough hasn't been refreshed for the reworked Starter Game project that shipped with Lumberyard 1.25. A fuller revision is in progress. |

Getting started with the asset bundling system to ship a game release is the job of the [Build and bundle assets for release in Lumberyard](asset-bundler-tutorial-release.md) walkthrough. What that first pass leaves out, though, is the scenario most titles actually hit. Here you'll learn the bundling workflow for a common case: games that fetch extra content once the player is already in. The walkthrough demonstrates assembling a release build whose game levels each sit in their own asset bundles, stripped of the base game's contents.

Three areas get covered in this topic:
+ Bringing a fresh level plus some basic content into the Starter Game project.
+ Carving the assets into several bundles, one per game level.
+ Running that new build both with and without the extra bundles attached.

### Prerequisites

Finishing [Build and bundle assets for release in Lumberyard](asset-bundler-tutorial-release.md) is a prerequisite for this walkthrough. With that tutorial behind you, the following should already be on hand:
+ A bundled release of Starter Game located at `%USERPROFILE%\StarterGameRelease`
+ The `startergame_pc.assetlist` and `engine_pc.assetlist` asset list files used to generate the starter game asset bundles.

Some familiarity with the [Amazon Lumberyard Asset List Comparison Operations](asset-bundler-list-operations.md) will serve you well here too.

### Create a second level

This stretch of the walkthrough has you author a new Starter Game level that shows a static scene holding just one entity.

1. Start the editor and make a second level, giving it the name **level2**.

1. Add a camera by right-clicking in the viewport and picking **Create camera entity from view**.

1. Place an object in front of the camera. To get the object you add positioned right, you may have to dolly the perspective view back a little so the camera's view frustum is fully visible and you can judge where the object belongs.

1. Right-click in the viewport somewhere inside the camera frustum and pick **Create entity** to spawn a fresh entity in the level.

1. Within the Asset Browser view, look up the **am_rock_boulder_01.cgf** mesh.

1. Drop the boulder mesh onto the entity you just created.

1. Run your game inside the editor to confirm the boulder is visible from the camera's spot. Pick **Game** > **Play Game** (Ctrl-G). If the boulder isn't in frame, reposition it with the editor's **Move** tool until it sits inside the camera's view.

1. Save the level with **File** > **Save** (Ctrl-S).

1. Export the level by choosing **Game** > **Export to Engine** (Ctrl-E).

1. Close the editor.

### Generate the new content bundle

Over in the [Build and bundle assets for release in Lumberyard](asset-bundler-tutorial-release.md) walkthrough you turned out a pair of `.pak` bundles for the release. Since the level you just built draws solely on assets that already ship bundled with your game, distributing nothing beyond the genuinely new content is easy. One handy capability that landed in Lumberyard Beta v1.24 and later is shipping a level's data inside its own `.pak` rather than bundling it with the auxiliary game data.

Across this part of the walkthrough you'll assemble a new asset list off the `level2.pak` dependencies, drop any entries already carried in `startergame_pc.pak`, and package the level so it's ready to hand out.

##

1. Build the seed list and asset list for `level2.pak`:

```
   Bin64vc141\AssetBundlerBatch.exe seeds --addSeed levels\level2\level.pak --seedListFile dlc_level2.seed
   Bin64vc141\AssetBundlerBatch.exe assetLists --seedListFile dlc_level2.seed --assetListFile dlc_level2_all.assetlist
   ```

1. Compute the *complement* of the assets across `startergame_pc.assetlist` from the earlier walkthrough and `dlc_level2_all_pc.assetlist`. That yields a fresh asset list holding only the game content unique to `level2`.

```
   Bin64vc141\AssetBundlerBatch.exe compare --comparisonType complement ^
       --firstAssetFile startergame_pc.assetlist ^
       --secondAssetFile dlc_level2_all_pc.assetlist ^
       --output dlc_level2.assetlist
   ```
**Important**
Here the order in which you supply `--firstAssetFile` and `--secondAssetFile` is required. A complement comparison keeps whatever sits in `secondAssetFile` that isn't referenced in `firstAssetFile` — not the reverse. Every detail is in [Amazon Lumberyard Asset List Comparison Operations](asset-bundler-list-operations.md).

1. Compute the *complement* of the assets across `engine_pc.assetlist` from the earlier walkthrough and `dlc_level2_pc.assetlist`. Doing that pulls engine-specific content out of the `level2` assets.

```
   Bin64vc141\AssetBundlerBatch.exe compare --comparisonType complement ^
       --firstAssetFile engine_pc.assetlist ^
       --secondAssetFile dlc_level2_pc.assetlist ^
       --output dlc_level2.assetlist ^
       --allowOverwrites
   ```

1. Build the asset bundle for `level2`:

```
   Bin64vc141\AssetBundlerBatch.exe bundles --assetListFile dlc_level2_pc.assetlist --outputBundlePath %USERPROFILE%\StarterGameRelease\startergame\dlc_level2.pak
   ```

### Test the new level in release

1. Bring up a console and move to the release directory at `%USERPROFILE%\StarterGameRelease`

1. Fire up the new map:

```
   release\StarterGameLauncher.exe +map level2
   ```

When it all works, a similar scene should appear.

### Conclusion

You've now got a working sample of a PC game release on Lumberyard that pulls from multiple asset bundles. None of these bundles repeat the same files, and the workflow you just ran through mirrors how a downloadable-content system would push fresh content into a title that's already shipped.

### Next Steps

Pick up the next walkthrough in this series to learn how to bundle patch updates rather than wholly new content: [Create content patches with Lumberyard](asset-bundler-tutorial-content-patches.md).

## AZ::Event

### AZ::Event<...>

You turn to the `AZ::Event` template class for publishing and subscribing to single-value messages among your game's various components. Its job is to supplant the value-based event pub/sub patterns that today lean on EBus, only with far simpler syntax. The wins from this newer system are several: leaner code, a smaller file count, the disappearance of bulky aggregate interfaces in cases where a handler wants only some of the events, and snappier dispatch of value changes out to the handlers that subscribed.

Defined as the C++ template `template <typename... Params>`, `AZ::Event` lives in this header: `%INSTALL-ROOT%\dev\Code\Framework\AzCore\AzCore\Ebus\Event.h`

**Important**
As of Amazon Lumberyard version 1.24, `AZ::Event `limitations include the following:
The event system runs single-threaded only. Handlers should call `Connect()` and `Disconnect()` from the very thread dispatching the events.
A handler can bind only to an event instance that already exists. Binding ahead of an event's creation isn't possible (the way it is with an address-by-ID EBus).
Any one handler can bind to only a single event. Wiring one handler to several events isn't allowed.
Handlers produce no return results. The handler function signature is required to return void.
There's no event queuing. You could build a queue as a modular handler wrapper, but under the single-threaded implementation every event dispatches to all handlers immediately.

Along with a `Handler` class, `AZ::Event` supplies these explicit constructors:
+ `Handler(std::nullptr_t)`
+  `Handler(Callback callback)`
+ `Handler(const Handler& rhs)`
+ `Handler(Handler&& rhs)`

`AZ::Event::Handler` has the following methods defined on it:
+ To connect to a `Handler` instance: `void Connect(Event<Params...>& event);`
+ To disconnect from a `Handler` instance: `void Disconnect();`

**Example usage**
+ To create an event for handling, declare an instance of `AZ::Event` with the following C++ syntax:

`AZ::Event<{type}> {name_of_event};`

For example, to declare an event that can publish a Boolean value:

`AZ::Event<bool> isPlayerActive;`
+ To declare a handler that will process the event when it is signaled:

`AZ::Event<bool>::Handler playerActiveHandler([]({type} value) {});`

For example, to create a handler for the event from the previous example:

`AZ::Event<bool>::Handler playerActiveHandler([](bool value) {});`

Once both the event and its handler are declared in your header, connecting to and signaling that event is open to you. The simple example here builds on the declarations and calls shown just above:

```
// Declaration in your header
AZ::Event<bool> isPlayerActive; // Declare the event
AZ::Event<bool>::Handler playerActiveHandler([](bool value) {}); // Declare our handler

// Usage in your code
handler.Connect(isPlayerActive); // Connect the handler to to our event
// ...
isPlayerActive.Signal(true); // Signal the event to inform subscribers that the player is active
```

A meatier example follows: it fires several events and leans on a class for handling them:

```
class ExampleEventComponent
   : public AZ::Component
{
public:
    using Event1Type = AZ::Event<const AZ::Vector3&>;
    using Event2Type = AZ::Event<float, float>;

void Tick()
    {
        // Update component state
        if (value1Changed)
        {
            m_event1.Signal(value1);
        }

if (value2Changed)
        {
            m_event2.Signal(value2.x, value2.y);
        }
    }

void ConnectEvent1Handler(Event1Type::Handler& handler) { handler.Connect(m_event1); }
    void ConnectEvent2Handler(Event2Type::Handler& handler) { handler.Connect(m_event2); }
private:
    Event1Type m_event1;
    Event2Type m_event2;
};

class ExampleHandlerComponent
   : public AZ::Component
{
public:
    ExampleHandlerComponent()
       : m_handler1([this](const AZ::Vector3& value) { this->OnEvent1Invoked(value); })
       , m_handler2([this](float value2x, float value2y) { this->m_value2x = value2x; this->m_value2y = value2y;})
    {
    }

void Activate()
    {
        ExampleEventComponent* eventComponent = GetEntity()->FindComponent<ExampleEventComponent>();
        if (eventComponent)
        {
            eventComponent->ConnectEvent1Handler(m_handler1);
            eventComponent->ConnectEvent2Handler(m_handler2);
        }
    }

void OnEvent1Invoked(int32_t value) { // do something with value }
private:
    ExampleEventComponent::Event1Type::Handler m_handler1;
    ExampleEventComponent::Event2Type::Handler m_handler2;
};
```

**Performance**
`AZ::Event` comes in roughly 20% faster than even EBus's lambda syntax, and more than 40% faster than EBus's member-function-pointer model. Those deltas scale linearly with handler count, so `AZ::Event` stays 40% ahead of standard EBus member function pointers whether you've got 1,000 handlers attached or 1,000,000.

For a side-by-side of the EBus handler implementation against `AZ::Event`, the EBus version of signaling one value's change reads as follows.

```
// Single-value message handler using EBus

// Bus interface
class EBusEventExample
    : public AZ::EBusTraits
{
public:
    using MutexType = NullMutex;
    static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Multiple;
    static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::Single;
    virtual void OnSignal(int32_t) = 0;
};
using EBusEventExampleBus = AZ::EBus<EBusEventExample>;

// Bus implementation
class EBusEventExampleImpl
    : public EBusPerfBaselineBus::Handler
{
public:
    EBusEventExampleImpl() { EBusEventExampleBus::Handler::BusConnect(); }
    ~EBusEventExampleImpl() { EBusEventExampleBus::Handler::BusDisconnect(); }
    void OnSignal(int32_t) override {}
};

// Usage
EBusEventExampleImpl handler;
EBusEventExampleBus::Broadcast(&EBusEventExample::OnSignal, 1);
```

And here's the same work carried out with `AZ::Event`.

```
// Single-value message handler implemented using AZ::Event
AZ::Event<int32_t> event; // Declare the event
AZ::Event<int32_t>::Handler handler([](int32_t value) {}); // Declare our handler

// Usage
handler.Connect(event); // Connect the handler to our event
event.Signal(1); // Signal an event, this will invoke our handler's lambda
```

Notice the trimmed line count, along with the plainer overall pattern. Take it for a spin: port a few of your existing EBus message handlers over to `AZ::Event`, then put them through the unit tests and benchmarks that ship with it.

### Unit testing and benchmarking

The `AZ::Event `system ships with a batch of unit tests and benchmarks that confirm correct behavior and verify the performance edge over an equivalent EBus implementation.

To exercise the unit tests, hand these command-line arguments along to the `AzTestRunner`:

%INSTALL-ROOT%\dev\Bin64vc141.Test\AzCoreTests.dll AzRunBenchmarks --pause-on-completion --benchmark_filter=`BM_E`ventPerf*

The unit testing output should look like this.

```
[==========] Running 7 tests from 1 test case.
[----------] Global test environment set-up.
[----------] 7 tests from EventTests
[ RUN      ] EventTests.TestHasCallback
[       OK ] EventTests.TestHasCallback (0 ms)
[ RUN      ] EventTests.TestScopedConnect
[       OK ] EventTests.TestScopedConnect (0 ms)
[ RUN      ] EventTests.TestEvent
[       OK ] EventTests.TestEvent (1 ms)
[ RUN      ] EventTests.TestEventMultiParam
[       OK ] EventTests.TestEventMultiParam (0 ms)
[ RUN      ] EventTests.TestConnectDuringEvent
[       OK ] EventTests.TestConnectDuringEvent (0 ms)
[ RUN      ] EventTests.TestDisconnectDuringEvent
[       OK ] EventTests.TestDisconnectDuringEvent (0 ms)
[ RUN      ] EventTests.TestDisconnectDuringEventReversed
[       OK ] EventTests.TestDisconnectDuringEventReversed (1 ms)
[----------] 7 tests from EventTests (9 ms total)
```

For the benchmarks, feed this set of command-line arguments into the `AzTestRunner`:

%INSTALL-ROOT%\dev\Bin64vc141.Test\AzCoreTests.dll AzRunBenchmarks --pause-on-completion --benchmark_filter=`BM_E`ventPerf*

The benchmark output should look like this.

```
Benchmark name                     benchmark time   cpu time   iterations
BM_EventPerf_EventEmpty               16869 ns      16881 ns      40727
BM_EventPerf_EventIncrement           20124 ns      20508 ns      37333
BM_EventPerf_EBusEmpty                29421 ns      29157 ns      23579
BM_EventPerf_EBusIncrement            29686 ns      29297 ns      22400
BM_EventPerf_EBusIncrementLambda      24516 ns      24554 ns      28000
```
