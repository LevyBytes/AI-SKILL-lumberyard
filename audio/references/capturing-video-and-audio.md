# Capturing Video And Audio, Demo And Video Capture, Using Gradients To Create Random Distribution, Working With The Event Bus Ebus System

> Lumberyard Audio (Wwise, ATL) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Capturing Video and Audio; Demo and Video Capture; Using Gradients to Create Random Distribution; Working with the Event Bus \(EBus\) system.

## Capturing Video and Audio

### Capturing Video and Audio

This walkthrough covers configuring the Lumberyard editor (or game) so that it can capture video. The video that Lumberyard produces comes out as individual frames. When you need it, the engine can also write stereo or 5.1 surround audio in `.wav` format. The captured output is editable in any of the widely available video editing packages.

### Preparation

Before you kick off the video and audio streams for capture, you have to set a few options that govern how the video gets recorded. Those options are set through console commands. Rather than typing the commands straight into the console each time, you can save time by writing configuration files that run them for you. Sample configuration files appear later in this topic.

The sections that follow walk through the settings together with the console commands that set them.

### Video Settings

### Frame Size and Resolution

By default, the height and width of frames captured in the editor match the exact view size of your rendered perspective window. You change that view size by re-scaling the perspective window, or by right-clicking the top-right corner of the perspective viewport where the frame size appears.

Lumberyard Editor and Launcher can also capture images at a higher resolution than what is rendered.

The console variables that now pair with Capture Frames are:
+ `r_CustomResHeight=N` - Sets the frame height you want, given as *N* pixels.
+ `r_CustomResWidth=M` - Sets the frame width you want, given as *M* pixels.
+ `r_CustomResMaxSize=P` - Caps the resolution the engine renders frames at, given as *P* pixels.
+ `r_CustomResPreview=R` - Controls whether, and how, the preview shows in the viewport. The values *R* accepts are:
****
[[See the AWS documentation website for more details]]

### Frames Per Second

As you settle on a frames-per-second value, keep the following in mind:
+ NTSC standard video runs at roughly 30 frames per second, which strikes a solid balance between quality and file size.
+ High quality video can reach as high as 60 frames per second, but the quality gain from those extra frames is hard to notice and eats up a lot of disk space.
+ Video below 24 FPS (a cinema standard) won't look smooth.

For a fixed frame rate, use this command:

```
t_fixedstep N
```

Here *N* sets the time step. The time step comes from the formula

```
step = 1 second/<number of frames>
```

A table of common time-step values follows.

****

| FPS | Time Step |
| --- | --- |
| 25 (PAL) | 0.04 |
| 30 | 0.033333333 |
| 60 | 0.0166666667 |

### Video Capture File Format

Captured stills can be saved in a handful of different file formats. For average quality, `.jpeg` is a sensible pick. The  and `.bmp` formats suit higher quality, while `.hdr` is the choice for stills that rely on [high-dynamic-range imaging].

To set the capture file format, use the console command

```
capture_file_format N
```

Here *N* is `jpg`, `bmp`, `tga` or `hdr`.

### Video Capture File Location

By default, captured frames go into the `<root>\CaptureOutput` directory. To point them somewhere else, use the command:

```
capture_folder N
```

Here *N* is the name of the custom directory.

**Warning**
Once a recording begins, the captured frames go into whatever directory is currently set and will overwrite any existing files that share their names. To keep from losing work, set up a separate directory for each recording, or relocate the existing files elsewhere before you start.

### Starting and Ending the Video Recording

With the values from the earlier sections in place, you can begin the recording using this command:

```
capture_frames N
```

Set *N* to **1** to begin recording; set *N* to **0** to end it.

### Audio Settings

To begin, decide whether you need stereo or 5.1 surround audio, then adjust your audio settings to match in the Windows control panel.

### Deactivating the Sound System

Once you've loaded the level you intend to capture, you have to turn off the sound system so the audio output can be redirected to a file. Deactivate the sound system with the command:

```
#Sound.DeactivateAudioDevice()
```

This sends the sound output into a `.wav` file in the game's root directory. The audio won't play in real time; instead it's tied exactly to the time step you set earlier.

To write the captured sound, use the command:

```
s_OutputConfig N
```

Setting *N* to `3` turns on the non-realtime writing of sound into the `.wav` file. Setting *N* to `0` selects auto-detection (the default).

### Reactivating the Sound System

To restore the sound system, use the command:

```
#Sound.ActivateAudioDevice()
```

This produces a `.wav` file in the game's root directory. Writing to that file continues until you run the following sequence of commands to deactivate the audio device:

```
#Sound.DeactivateAudioDevice()
```

```
s_OutputConfig 0
```

```
#Sound.ActivateAudioDevice()
```

**Tip**
These commands do reset the sound system, yet some sounds stay silent until they're triggered correctly again — looped sounds especially. To get looped sounds going, start recording the video and audio first, then walk into whatever area sets off the looped sounds you want captured.

### Configuration Files

### Creating Configuration Files
+ So that several recordings all use identical settings, build one configuration file you can apply to each. That way every captured file ends up in the same format.

A sample configuration file:

```
  sys_spec = 4
  Fixed_time_step 0.0333333333
  Capture_file_format jpg
  Capture_folder myrecording
  r_width 1280
  r_height 800
  ```

The `sys_spec = 4` command pushes the game's graphics settings to "very high" for the best-looking output.
+ To make starting and stopping a recording quicker, you can write two configuration files: one that begins the video and one that ends it.
  + For starting a recording, use a config file like this:

```
    #Sound.DeactivateAudioDevice()
    s_OutputConfig 3
    #Sound.ActivateAudioDevice()
    Capture_frames 1
    ```
  + For stopping a recording, use a config file like this:

```
    Capture_frames 0
    #Sound.DeactivateAudioDevice()
    s_OutputConfig 0
    #Sound.ActivateAudioDevice()
    ```

#### Executing the Config Files

To launch the config file, open the console and type the command below:

```
Exec N
```

Here *N* is the name of the config file.

## Demo and Video Capture

### Demo and Video Capture

This section gathers information on recording videos for benchmarking. It also covers capturing audio and video, either from the **Perspective** viewport inside Lumberyard Editor or in game mode through the launcher.

**Topics**
+ [Capturing Video and Audio](demo-video-capture-av.md)
+ [Recording Time Demos](recording-time-demos.md)

## Using Gradients to Create Random Distribution

### Using Gradients to Create Random Distribution

Gradients show up across many parts of Lumberyard, including audio and AI. In dynamic vegetation especially, they're valuable for giving the spread of plants a believably random appearance.

To make distribution look random, lean on gradients to drive both random selection and random placement.

Before tackling these procedures, you first have to [create a vegetation layer](dynamic-vegetation-procedures-create-vegetation-layer.md).

With random selection, the plant chosen for any given grid point can differ. How likely an asset is to be picked comes down to the weight you give it. Weight-based random selection is built with the **Vegetation Asset Weight Selector** component.

With random placement, certain grid points carry vegetation while others stay bare. The **Vegetation Distribution Filter** caps how much vegetation the **Vegetation Layer Spawner** component generates.

**Topics**
+ [Creating Weight-Based Random Selection](vegetation-random-distribution-selection.md)
+ [Random Placement Using the Vegetation Distribution Filter](vegetation-random-distribution-placement.md)

## Working with the Event Bus \(EBus\) system

### Working with the Event Bus (EBus) system

Event buses (EBuses) are the general-purpose communication system Lumberyard relies on to send notifications and take in requests. They're configurable and accommodate a broad set of use cases.

To talk to the engine or to other components in Lumberyard, pull in the relevant component's or system's EBus or API header in your code, then issue calls against the EBuses it exposes. This lets you swap engine-level system APIs for ones you implement in a gem. You could, for instance, replace Lumberyard's audio system with your own EBus handler, giving you full control over audio with no need to recompile the engine.

For examples of EBus usage, see [Usage and Examples](ebus-usage-and-examples.md).

For in-depth information about EBuses, including conceptual diagrams, see [Event Buses in Depth](ebus-in-depth.md).

For C++ API reference documentation on the core EBus code, see the [EBus API Reference] in the [Amazon Lumberyard C++ API Reference].

### How Components Use EBuses

There are two usual ways components rely on EBuses: dispatching events or handling requests. The bus that dispatches events is a `notification` bus, and the bus that takes requests is a `request` bus. A component might supply one kind, both kinds, or none at all. The EBus class serves both bus types, but you set each up differently. The sections below walk through configuring notification buses, event handlers, and request buses.

### **Notification Buses**

Events go out over notification buses. Handlers, each implementing a function to deal with the event, receive them. A handler connects to the bus first; from then on, each event the bus dispatches triggers the handler's function. This section covers wiring up a notification bus that dispatches an event together with a handler that receives it.

### Setting up a Notification Bus

**To set up a bus to dispatch events**

1. Define a class that inherits from . This class will be the interface for the [EBus].

1. Override individual `EBusTraits` properties to shape how your bus behaves. The three `EBusTraits` notification buses most often override are `AddressPolicy`, which sets how many addresses the EBus holds; `HandlerPolicy`, which sets how many handlers may attach to each address; and `BusIdType`, the ID type used to address the EBus when addresses are in play. As an example, notification buses frequently want several addresses keyed by entity ID, so they replace the default `AddressPolicy` with  and set `BusIdType` to .

1. Declare a function for each event that the EBus will dispatch. Handler classes will implement these functions to handle the events.

1. Declare an EBus that takes your class as a template parameter.

1. Send events. Which function you pick to send the event hinges on the addresses you're targeting, whether a value comes back, the order handlers are called in, and whether the event is queued.
   + To reach every handler connected to the EBus, use . When an EBus carries multiple addresses,  lets you target only the handlers attached at a given ID. In performance-critical code you can skip the address lookup with the `Event()` variants that take a pointer rather than an ID.
   + When an event hands back a value, use  or  to capture the result.
   + To have handlers receive events in reverse, use  or .
   + To fire events asynchronously, queue them. A queued event waits to run until the queue is flushed. Turn on queuing by setting the  trait. Queue events with `QueueBroadcast()` or `QueueEvent()`, and flush the queue with `ExecuteQueuedEvents()`.

### Setting up a Handler

**To enable a handler class to handle the events dispatched by a notification bus**

1. Derive your handler class from `<BusName>::Handler`. As an example, a class meant to handle tick requests should derive from .

1. Implement the EBus interface so the handler class knows how to deal with the events. With the tick bus, for instance, a handler class would implement `OnTick()`.

1. Connect to and disconnect from the bus at the right spots inside your handler class's code. Call `<BusName>:Handler::BusConnect()` to attach and `<BusName>:Handler::BusDisconnect()` to detach. When the handler class is a component, connect inside `Activate()` and disconnect inside `Deactivate()`. Non-components usually connect in the constructor and disconnect in the destructor.

### **Request Buses**

A request bus takes in and services requests. As a rule, just one class handles the requests for a given request bus.

### Setting up a Request Bus

The first several steps for a request bus mirror those for a notification bus. Beyond that, you also have to write the handlers that service the requests.

**To set up a request bus**

1. Define a class that inherits from `EBusTraits`. This class will be the interface for requests made to the EBus.

1. Override individual `EBusTraits` properties to shape how your bus behaves. The two `EBusTraits` request buses most often override are `AddressPolicy`, which sets how many addresses the EBus holds, and `HandlerPolicy`, which sets how many handlers may attach to each address. Since a request bus usually has just one handler class, for example, request buses commonly swap the default handler policy for .

1. Declare a function for each event the handler class will field requests about. Other classes call these functions to make requests of the handler class.

1. Declare an EBus that takes your class as a template parameter.

1. Implement a handler for the events as described in the previous section [Setting up a Handler](#event-bus-intro-setting-up-a-handler).
