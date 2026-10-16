# SaveData Gem: SaveData Gem, Making Requests to Save Data, Saving Data for Local User IDs, Getting Save Data Notifications, Save Data Code Example

<a id="source-savedata-gem"></a> <a id="source-savedata-gem-1"></a> <a id="source-making-requests-to-save-data"></a> <a id="source-saving-data-for-local-user-ids"></a> <a id="source-getting-save-data-notifications"></a> <a id="source-save-data-code-example"></a>

The SaveData gem rolls all of Lumberyard's game-save and per-user-save functionality into one platform-agnostic group of API operations.

Illustration: The SaveData gem in Project Configurator. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-save-data.md)).

For how to turn gems on, see [Enabling Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-using-project-configurator.md).

Under the hood the gem relies on the [Event Bus (EBus)](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md), which is Lumberyard's all-purpose system for sending notifications and handling requests. Route any save- or load-related requests for persistent user data through the gem's `SaveDataRequests` bus, and subscribe to the `SaveDataNotifications` bus to hear about persistent-save notifications.

### Making Requests to Save Data

A few things are worth remembering whenever you issue save or load requests on the `SaveDataRequestBus`:
+ All the gem itself does is save and load raw data buffers. It's on your game to serialize and deserialize that data in whatever format — JSON, XML, or otherwise — suits you. That said, convenience functions exist for saving or loading an object that's been reflected with an `[`AZ::SerializeContext`](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-reflection-serialization-context.md)`.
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
