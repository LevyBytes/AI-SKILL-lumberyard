# Legacy Terrain Gem, Lightning Arc Gem, Multiplayer Gem, The Multiplayer Lobby Component ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Legacy Terrain Gem; Lightning Arc Gem; Multiplayer Gem; The Multiplayer Lobby Component; Physics Entities Gem; PhysX; Add modular features and assets with Gems; Slice Favorites; UiBasics Gem; Video Playback Gem; Video Playback Bink Gem; Visibility; SaveData Gem; Starting Point Input Gem.

## Legacy Terrain Gem

### Legacy Terrain Gem

Lumberyard 1.24 and newer rely on the Legacy Terrain Gem to switch on the legacy terrain system. With it in place, the **Legacy Terrain** level component in the **Level Inspector** becomes your way to put terrain into a level. Open a pre-1.24 level that used the legacy terrain system in Lumberyard 1.24 or later and you'll see a warning, after which the new **Legacy Terrain** level component is added to it automatically. Brand-new levels get that component out of the box.

![[The Legacy Terrain Gem for Lumberyard.]]

**Note**
From Lumberyard 1.24 onward, the Legacy Terrain Gem ships enabled by default on Lumberyard projects and is what the legacy terrain system needs to run.
For more information about Gems, see the [Gems documentation](gems-system-gems.md).

No fresh terrain-editing tools arrive with the Legacy Terrain Gem. You still build terrain texture layers in the **Terrain Texture Layers** editor, paint heightmaps in the **Terrain Editor**, and sculpt or paint terrain inside the **Perspective** viewport using the **Terrain Tool**. For more information about editing terrain, see [Creating Terrain](terrain-intro.md).

Alongside the gem, Lumberyard 1.24 ships a new terrain API: [`AzFramework::Terrain::TerrainDataRequestBus`](component-legacy-terrain-api.md). The legacy terrain system has been reworked to fold this new API in. The point of the new API is to let you drop in your own terrain system in place of the legacy one with far less friction. Meanwhile the legacy terrain APIs in `I3DEngine.h` and `ITerrain.h` are now flagged for deprecation. If your project still calls them, move your code over to the new `AzFramework::Terrain::TerrainDataRequestBus` as soon as you can — the legacy ones are slated for removal in a later release.

### Disable terrain editor tools

By default Lumberyard compiles the terrain-editing tools. Turn the Legacy Terrain Gem off, though, and a WAF configure-time warning fires, because terrain can no longer be added to a level and the tools therefore do nothing.

If the Legacy Terrain Gem isn't part of your project, you can switch the terrain-editing tools off in the WAF build settings. Take either of these routes.
+ Hand-edit the build flag `enable_legacy_terrain_editor` to **False** in *`lumberyard_version`*`\dev\_WAF_\``user_settings.options:`

```
  [Build Options]
  ...
  enable_legacy_terrain_editor = False
  ...
  ```
+ Adjust the `enable_legacy_terrain_editor` value through the Lumberyard WAF options dialog.

1. Bring up the Lumberyard WAF options from *`lumberyard_version`*\dev by running the command below.

```
     lmbr_waf show_option_dialog
     ```
![[WAF build options for legacy terrain editor.]]

1. Locate the **enable_legacy_terrain_editor** entry on the **Build** tab and clear its check box on the right to switch the terrain-editing tools off.

### Legacy terrain system
+ [Legacy Terrain level component](component-legacy-terrain.md)
+ [TerrainDataRequestBus API](component-legacy-terrain-api.md)

## Lightning Arc Gem

### Lightning Arc Gem

Believable electrical arcing and sparking between points in a level is what the Lightning Arc Gem produces.

For as long as it's running, the entity randomly throws a fresh electrical arc toward the target entities it's been assigned. It can set off new sparks whether you're in game mode or in **AI/Physics** mode.

![[Add the Lightning Arc gem to your game to enable lightning effects.]]

## Multiplayer Gem

### Multiplayer Gem

Adding straightforward network capability to a game — without wading deep into the particulars or heavy customization — is what the Multiplayer Gem is built for. To pull that off, Lumberyard supplies a Multiplayer Lobby component along with CVars for everyday networking.

There's also the [Multiplayer sample project](sample-project-multiplayer-enhanced.md), which demonstrates how to build and lay out multiplayer games that exercise the various capabilities of the [GridMate networking](network-intro.md) library.

For more information about networking in Lumberyard, see [Using Lumberyard Networking](network-intro.md).

**Topics**
+ [The Multiplayer Lobby Component](gems-system-gem-multiplayer-lobby-component.md)
+ [Multiplayer Gem CVars](gems-system-gem-multiplayer-cvars.md)

## The Multiplayer Lobby Component

### The Multiplayer Lobby Component

Lumberyard's component entity system gives you a self-contained lobby: attach the `MultiplayerLobbyComponent` to a component entity in a scene. That basic lobby can handle the following:
+ Search for an active game session
+ Create a visual list of game sessions
+ Join a particular game session
+ Create a game session
+ Name a game session
+ Determine the map to load into
+ Report errors

### Supported Session Services

Every one of Lumberyard's session services works with the `MultiplayerLobbyComponent`, `LANSessionService` and `GameLiftSessionService` included.

### Configuration Settings

The `MultiplayerLobbyComponent` exposes configuration settings for tailoring the hosted sessions it spins up.

****

| Setting | Description |
| --- | --- |
| Max Players | How many players at most may join the session. |
| Port | Which port the game session runs on. |
| Enable Disconnect Detection | Switches disconnect detection on. A player whose connection misses the host's inquiries within the timeout window gets dropped from the session. |
| Timeout | How long, in milliseconds, a client has to answer the host's inquiries before being dropped, when disconnect detection is on. |
| Default Map | What the display's Map field starts out as. |
| Default Server Name | What the display's Server Name field starts out as. |
| Default Matchmaking Config | What the Matchmaking Config for GameLift starts out as. |

**Note**
Setting up encryption isn't this component's job, but it will use encryption when that's already turned on. So if you want encryption with the component, get encryption configured beforehand.

### LAN Lobby Description

A sample LAN lobby and its parts appear in the image below.

![[Sample lobby displaying a server result]]

1. **Return** – Leaves the current lobby and goes back to the `SessionService` selection screen.

1. **Session List** – Fills with the server results of a successful `GridSearch`. It shows every available session, each session's name, and how many players are in each.

1. **Refresh** –Runs a `GridSearch` against the chosen `SessionService` and lists what comes back in the session list.

1. **Join** – Tries to join whichever session is selected in the list. Any error pops up a message. With no `GridSession` selected, the option is greyed out.

1. **Create a Server** – These text boxes are where you set up sessions.
   + **Server Name** – Sets the name shown in the session list once `GridSession` instances are searched for and the created `GridSession` comes back.
   + **Map** – Names the map to load when the `GridSession` is created successfully.

1. **Create Server** – Tries to stand up a `GridSession` in the chosen `SessionService`.

### GameLift Lobby Description

A sample GameLift lobby and its parts appear in the image below.

![[Sample GameLift lobby create window]]

1. **Return** – Leaves the current lobby and goes back to the `SessionService` selection screen.

1. **Create Server / Join Server / FlexMatch** – Radio buttons that flip the details window to match the one selected. (Current selection = Create Server).

1. Use these text boxes to configure sessions:
   + **ServerName** – Sets the name shown in the session list once `GridSession` instances are searched for and the created `GridSession` comes back.
   + **Map Name** – Names the map to load when the `GridSession` is created successfully.

1. Need to fill only one of the below:
   + **Queue Name** – Queue to use to create the server game session (First priority).
   + **Fleet Id** – Fleet id to use to create the server game session (Second priority).
   + **Alias Id** – Alias id to use to create the server game session (Second priority).

1. **Create Server** – Tries to stand up a `GameLiftSession` in the chosen GameLift fleet or queue.

![[Sample GameLift lobby join window]]

1. Need to fill only one of the below:
   + **Queue Name** – Queue to use to join a server game session (First priority).
   + **Fleet Id** – Fleet id to use to join a server game session (Second priority).
   + **Alias Id** – Alias id to use to join a server game session (Second priority).

1. **SessionList** – Fills with the server results of a successful `GridSearch`. It shows every available session, each session's name, and how many players are in each.

1. **Refresh** – Searches for available game sessions by queue, fleet, or alias. Shows the results as a list in the session list.

1. **Join** – Tries to join whichever session is selected in the list. Any error pops up a message. With no `GridSession` selected, the option is greyed out.

![[Sample GameLift lobby FlexMatch matchmaking window]]

1. **Config Name** – Matchmaking configuration to use to start GameLift matchmaking.

1. **Start Matchmaking** – Calls the GameLift service to try placing the player into an available game session according to the matchmaking config. When it works, the player joins that session.

## Physics Entities Gem

### Physics Entities Gem

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

What the Physics Entities Gem bundles is a set of physics entities for staging physical events — explosions, gravity fields, wind — or for physicalizing objects such as cloth, breakables, and ropes. Where a physical entity belongs to a body rather than an event, it gets attached to an object.

**To access the Physics entities**

1. On the **Objects** tab of the **Rollup Bar**, choose **Entity**.

1. Open up **Physics**.

1. Drag the entity into the viewport, into your level.

## PhysX

### PhysX

Lumberyard's PhysX system operates on entities to deliver lifelike physical effects like collision detection and rigid-body dynamics. Switch the PhysX gem on to bring the PhysX system to your game project.

![[PhysX gem in Lumberyard.]]

For more information, see [Simulating physics behavior with the PhysX system](physx-intro.md).

## Add modular features and assets with Gems

### Add modular features and assets with Gems

Gems bundle code and assets together to extend your game projects. Through [Programming with Gems](gems-system.md) you can pick exactly the features and assets a project needs and leave the unneeded components out. The full set that ships with the engine is listed in [Gems Available in Lumberyard](gems-system-ref.md).

There are two kinds of Gem in Lumberyard:
+ **Code & Assets** – Bundles assets together with code that acts on those assets.
+ **Assets Only** – Bundles assets alone, with no code.

You'll find every Lumberyard gem in this directory:

`lumberyard_version\dev\Gems`

Whatever gems you turn on are picked up and built automatically by the integrated [Using the Waf Build System](waf-intro.md).

**Note**
Enabling **Code & Assets** Gems requires that you tick the **Compile the game code** option in Lumberyard Setup Assistant; **Assets Only** gems don't need it. See [Running Lumberyard Setup Assistant](lumberyard-launcher-using.md) for details.

Gems can be turned on either through the [Project Configurator](configurator-projects.md) or via the command line ([`Lmbr.exe`](lmbr-exe.md)).

**Topics**
+ [Enabling Gems](gems-system-using-project-configurator.md)
+ [Creating a Gem](gems-system-gems-creating.md)
+ [Programming with Gems](gems-system.md)
+ [Gems Available in Lumberyard](gems-system-ref.md)

## Slice Favorites

### Slice Favorites

The **Slice Favorites** gem lets you mark a slice as a favorite right in the **Asset Browser**.

Once a slice favorite exists, reaching it and dropping it into your scenes from the **Entity Outliner** becomes effortless.

![[Use the Project Configurator to enable the Slice Favorites gem.]]

See [Slice Favorites](component-slice-favorites.md) for more.

## UiBasics Gem

### UiBasics Gem

The UiBasics Gem gathers a set of assets meant to serve as defaults for the Lumberyard UI Editor — a few basic UI prefabs (image, text, button, and text input) plus the textures those prefabs depend on. See [Creating and Customizing Project User Interfaces](ui-editor-intro.md) for more.

## Video Playback Gem

### Video Playback Gem

The Video Playback gem lets you run video during a game or level loading screen, or onto textures inside your Lumberyard level. Turning the gem on also enables the Video Playback component. For how to ready Lumberyard for video playback and wire it into your level, see [Video Playback](component-videoplayback.md).

For more on showing video during load screens, see [Defining Game and Level Load Screens](ui-editor-load-screens.md).

## Video Playback Bink Gem

### Video Playback Bink Gem

The Video Playback Bink gem plays video through RAD Game Tools' Bink video codec. Those videos can run in a game or level loading screen, or on textures within your Lumberyard level. Enabling the gem also enables the Video Playback Bink component. For how to prepare Lumberyard for video playback and set it up in your level, see [Video Playback Bink](component-videoplayback-bink.md).

For more on playing video in load screens, see [Defining Game and Level Load Screens](ui-editor-load-screens.md).

**Important**
Access to this gem requires a Bink license. To find out how to license Bink, get in touch with [RAD Game Tools].

## Visibility

### Visibility

Enable the Visibility gem in your game project and you gain the ability to attach the **[VisArea](component-vis-area.md)** component to an entity. That component lets you carve out a visibility area (vis area), which aids in managing visibility and culling across a scene.

![[Enable the Visibility gem to add support for the VisArea component.]]

## SaveData Gem

### SaveData Gem

The SaveData gem rolls all of Lumberyard's game-save and per-user-save functionality into one platform-agnostic group of API operations.

![[The SaveData gem in Project Configurator.]]

For how to turn gems on, see [Enabling Gems](gems-system-using-project-configurator.md).

Under the hood the gem relies on the [Event Bus (EBus)](ebus-intro.md), which is Lumberyard's all-purpose system for sending notifications and handling requests. Route any save- or load-related requests for persistent user data through the gem's `SaveDataRequests` bus, and subscribe to the `SaveDataNotifications` bus to hear about persistent-save notifications.

### Making Requests to Save Data

A few things are worth remembering whenever you issue save or load requests on the `SaveDataRequestBus`:
+ All the gem itself does is save and load raw data buffers. It's on your game to serialize and deserialize that data in whatever format — JSON, XML, or otherwise — suits you. That said, convenience functions exist for saving or loading an object that's been reflected with an [`AZ::SerializeContext`](component-entity-system-reflection-serialization-context.md).
+ Every save data buffer needs a unique string to identify it. On the majority of operating systems and devices, that string doubles as the filename the buffer is written to.

### Saving Data for Local User IDs

For SaveData operations tied to local user profiles, everything hinges on the local user ID, which uniquely marks a user on the local device. Bear these points in mind when working with local user IDs:
+ Tying a save data buffer to a local user ID is optional.
+ Buffers sharing a name can still be kept apart per local user ID.
+ Calling a save data function means either naming a local user ID or passing `AzFramework::LocalUserIdNone`. That requirement nudges you to think about whether the data really belongs to a particular user.
+ Data bound to a local user ID lands in a container or directory unique to that combination of user ID and application.
+ Data with no local user ID attached lands in a 'global' container or directory unique to the application alone.

To dig deeper into the `SaveDataRequests` bus, read the commented source at `lumberyard_version\dev\Gems\SaveData\Code\Include\SaveData\SaveDataRequestBus.h`.

### Getting Save Data Notifications

Every save and load the gem performs runs asynchronously, so you either subscribe to Save Data notifications or hand in a callback that fires once a save or load wraps up. That always happens on the main thread.

For more on the `SaveDataNotifications` bus, read the commented source at `lumberyard_version\dev\Gems\SaveData\Code\Include\SaveData\SaveDataNotificationBus.h`.

### Save Data Code Example

In the sample below, the SaveData gem is used to save and load both buffers and objects to and from persistent storage.

```
const AZ::u64 testSaveDataSize = 9;
const char* testSaveDataName = "TestSaveData";
char testSaveData[testSaveDataSize] = {'a', 'b', 'c', '1', '2', '3', 'x', 'y', 'z'};

void SaveBufferToPersistentStorage()
{
    SaveData::SaveDataRequests::SaveDataBufferParams params;
    params.dataBuffer.reset(testSaveData);
    params.dataBufferSize = testSaveDataSize;
    params.dataBufferName = testSaveDataName;
    params.callback = [](const SaveData::SaveDataNotifications::DataBufferSavedParams& onSavedParams)
    {
        if (onSavedParams.result != SaveData::SaveDataNotifications::Result::Success)
        {
            // Error handling
        }
    };
    SaveData::SaveDataRequestBus::Broadcast(&SaveData::SaveDataRequests::SaveDataBuffer, params);
}

void LoadBufferFromPersistentStorage()
{
    SaveData::SaveDataRequests::LoadDataBufferParams params;
    params.dataBufferName = testSaveDataName;
    params.callback = [](const SaveData::SaveDataNotifications::DataBufferLoadedParams& onLoadedParams)
    {
        if (onLoadedParams.result == SaveData::SaveDataNotifications::Result::Success)
        {
            // SaveDataNotifications::DataBuffer is a shared_ptr, so you can choose to either preserve the
            // buffer (by keeping a reference to it), or just let it go out of scope so it will be deleted.
                        SaveDataNotifications::DataBuffer loadedDataBuffer = onLoadedParams.dataBuffer;
            // Use the loaded data buffer...
        }
        else
        {
            // Error handling
        }
    };
    SaveData::SaveDataRequestBus::Broadcast(&SaveData::SaveDataRequests::LoadDataBuffer, params);
}

class TestObject
{
public:
    AZ_RTTI(TestObject, "{9CE29971-8FE2-41FF-AD5B-CB15F1B92834}");
    static void Reflect(AZ::SerializeContext& sc)
    {
        sc.Class<TestObject>()
            ->Version(1)
            ->Field("testString", &TestObject::testString)
            ->Field("testFloat", &TestObject::testFloat)
            ->Field("testInt", &TestObject::testInt)
            ->Field("testBool", &TestObject::testBool)
        ;
    }
    AZStd::string testString;
    float testFloat = 0.0f;
    int testInt = 0;
    bool testBool = false;
};

void SaveObjectToPersistentStorage()
{
    // Reflect the test object class (if not already done).
    AZ::SerializeContext serializeContext;
    TestObject::Reflect(serializeContext);

// Create a test object instance to save.
    AZStd::shared_ptr<TestObject> testObject = AZStd::make_shared<TestObject>();

// Setup the save data params
    SaveData::SaveDataRequests::SaveOrLoadObjectParams<TestObject> params;
    params.serializableObject = testObject;
    params.serializeContext = &serializeContext; // Omit to use the global AZ::SerializeContext instance
    params.dataBufferName = "TestSaveObject";
    params.callback = [](const SaveData::SaveDataRequests::SaveOrLoadObjectParams<TestObject>& callbackParams,
                         SaveData::SaveDataNotifications::Result callbackResult)
    {
        if (callbackResult != SaveData::SaveDataNotifications::Result::Success)
        {
            // Error handling
        }
    };
    SaveData::SaveDataRequests::SaveObject(params);
}

void LoadObjectFromPersistentStorage(const AzFramework::LocalUserId& localUserId = AzFramework::LocalUserIdNone)
{
    // Reflect the test object class (if not already done).
    AZ::SerializeContext serializeContext;
    TestObject::Reflect(serializeContext);

// Create a test object to load.
    AZStd::shared_ptr<TestObject> testObject = AZStd::make_shared<TestObject>();

// Setup the load data params
    SaveData::SaveDataRequests::SaveOrLoadObjectParams<TestObject> params;
    params.serializableObject = testObject;
    params.serializeContext = &serializeContext; // Omit to use the global AZ::SerializeContext instance
    params.dataBufferName = "TestSaveObject";
    params.callback = [](const SaveData::SaveDataRequests::SaveOrLoadObjectParams<TestObject>& callbackParams,
                         SaveData::SaveDataNotifications::Result callbackResult)
    {
        if (onLoadedParams.result == SaveData::SaveDataNotifications::Result::Success)
        {
            // Use the loaded data buffer...
            callbackParams.serializableObject;
        }
        else
        {
            // Error handling
        }
    };
    SaveData::SaveDataRequests::LoadObject(params);
}
```

## Starting Point Input Gem

### Starting Point Input Gem

Hand in hand with the [Input Management Framework](gems-system-gem-input.md) gem, the Starting Point Input gem translates raw, low-level input events into high-level gameplay actions. You could, for example, declare that pressing the keyboard spacebar fires off a gameplay action such as a jump.

![[Enable the Starting Point Input gem to interpret raw input and convert it to input events.]]

For how to work with input events, see the **[Input](component-input.md)** component.

For how to work with input gestures like touch, swipe, and rotate, see the [Gestures](gems-system-gem-gestures.md) gem.
