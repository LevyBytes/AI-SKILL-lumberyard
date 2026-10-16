# Design Considerations for Creating Mobile Games Using Lumberyard

<a id="source-design-considerations-for-creating-mobile-games-using-lumberyard"></a> <a id="source-design-considerations-for-creating-mobile-games-using-lumberyard-1"></a> <a id="source-application-lifecycle"></a>

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

Because Lumberyard runs across platforms, you can build your game without fixating on which platform(s) you ship to. That said, the sections below cover a few mobile-specific concerns, such as game logic, input, and the application lifecycle.

### Application Lifecycle

In the Project Configurator, Lumberyard ships a Process Life Management Gem demonstrating how to react to the various application lifecycle events — pausing the game, showing a modal splash screen, or doing whatever else is needed when your app loses focus. Connecting to the right EBus exposes system-specific events in C++, but Lumberyard also raises platform-agnostic events you can rely on across every supported platform.

****

| Lumberyard Application Lifecycle Events | [iOS] | [Android] |
| --- | --- | --- |
| OnApplicationConstrained | [applicationWillResignActive] | [onPause()] |
| OnApplicationUnconstrained | [applicationDidBecomeActive] | [onResume()] |
| OnApplicationSuspended | [applicationDidEnterBackground] | [onPause()] |
| OnApplicationResumed | [applicationWillEnterForeground] | [onResume()] |
| OnMobileApplicationWillTerminate | [applicationWillTerminate] | [onDestroy()] |
| OnMobileApplicationLowMemoryWarning | [applicationDidReceiveMemoryWarning] | [onLowMemory()] |

**To receive process lifecycle events in your game**

1. Derive your class from `AzFramework::ApplicationLifecycleEvents::Bus::Handler` (or `AzFramework::[Ios|Android|Windows]LifecycleEvents::Bus::Handler` for platform-specific events).

1. Override the functions corresponding to the events you wish to override:

```
   void OnApplicationConstrained(Event /*lastEvent*/) override;
   void OnApplicationUnconstrained(Event /*lastEvent*/) override;
   
   void OnApplicationSuspended(Event /*lastEvent*/) override;
   void OnApplicationResumed(Event /*lastEvent*/) override;
```

1. Connect to the event bus when you want to start listening for events (be sure to also disconnect when you no longer wish to receive them):

```
   ApplicationLifecycleEvents::Bus::Handler::BusConnect();
   ???
   ApplicationLifecycleEvents::Bus::Handler::BusDisconnect();
```

For a full working sample of subscribing and reacting to application events, look at the `Gems\ProcessLifeManagement\Code\Source\ProcessLifeManagementGem.h.cpp` directory.
