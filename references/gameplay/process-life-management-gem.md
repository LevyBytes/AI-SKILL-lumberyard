# Process Life Management Gem: Process Life Management Gem

<a id="source-process-life-management-gem"></a> <a id="source-process-life-management-gem-1"></a>

The Process Life Management gem is a worked example of reacting to the various application-lifecycle events the Lumberyard engine raises — letting you pause gameplay, show a modal splash screen, or run any other handling you need whenever your application gains or loses focus.

Even with this gem turned off, every system-specific event is reachable from C++ by connecting to the matching EBus. On top of those, Lumberyard emits platform-agnostic events as well, so the same handling can cover all the platforms it supports.

**Lumberyard Application Lifecycle Events**

| Lumberyard Application Lifecycle Events | [iOS] | [Android] |
| --- | --- | --- |
| OnApplicationConstrained | [applicationWillResignActive] | [onPause()] |
| OnApplicationUnconstrained | [applicationDidBecomeActive] | [onResume()] |
| OnApplicationSuspended | [applicationDidEnterBackground] | [onPause()] |
| OnApplicationResumed | [applicationWillEnterForeground] | [onResume()] |
| OnMobileApplicationWillTerminate | [applicationWillTerminate] | [onDestroy()] |
| OnMobileApplicationLowMemoryWarning | [applicationDidReceiveMemoryWarning] | [onLowMemory()] |

The `ProcessLifeManagementGem.h\ProcessLifeManagementGem.cpp` sample illustrates the workflow; the basic steps below are what you follow to start receiving process lifecycle events in a game of your own.

**To receive process lifecycle events in your game**

1. Make your class inherit from `AzFramework::ApplicationLifecycleEvents::Bus::Handler` (or, for events that are specific to one platform, from `AzFramework::[Ios|Android|Windows]LifecycleEvents::Bus::Handler`).

1. Provide overrides for whichever event functions you intend to handle:

```
   void OnApplicationConstrained(Event /*lastEvent*/) override;
   void OnApplicationUnconstrained(Event /*lastEvent*/) override;
               
   void OnApplicationSuspended(Event /*lastEvent*/) override;
   void OnApplicationResumed(Event /*lastEvent*/) override;
```

1. Attach to the event bus at the point where you want event delivery to begin, and remember to detach once you no longer need the events. The calls look like this:

```
   ApplicationLifecycleEvents::Bus::Handler::BusConnect();
   …
   ApplicationLifecycleEvents::Bus::Handler::BusDisconnect();
```
