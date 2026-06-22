# Using Profiler For Networking, Providing Your Own Interpolation Logic For The Transform Component

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Using Profiler for Networking; Providing Your Own Interpolation Logic for the Transform Component.

## Using Profiler for Networking

### Using Profiler for Networking

****
Profiler is a preview release and may change.

The Lumberyard Profiler tool lets you study how your game consumes network bandwidth, GridMate carrier connections and replica activity included. With the network-specific profilers you can dig further into what particular replica chunks, RPCs, and data sets are doing.

### Prerequisites

This topic takes for granted that you're familiar with Lumberyard networking and the Lumberyard Profiler tool. For Lumberyard networking, see [Using Lumberyard Networking](network-intro.md). For a primer on the Profiler tool, see [Profiler](profiler-intro.md).

**Topics**
+ [Prerequisites](#network-profilers-knowledge-prerequisites)
+ [Carrier Profiler](#network-profiler-carrier)
+ [Replica Activity Profiler](#network-profiler-replica-activity)

### Carrier Profiler

Within the Profiler tool, the GridMate channel holds **Carrier** and **Replica activity** profiler instances. The Carrier profiler detail view lets you study the bandwidth a chosen GridMate carrier connection is using.

**To open the detail view for the Carrier profiler**
+ Click the **Detailed Profiling Information** icon next to **Carrier** in the GridMate channel.

What you'll see in the Carrier profiler detail view summarizes, from every bit of data captured during the session, the bandwidth flowing through the GridMate carrier for the chosen connection. It reports the following:
  + **Total Sent/Total Received** – The full count of bytes sent and the full count of bytes received over the chosen connection.

+ **User Data Sent/User Data Received** – The user data sent and received over the chosen connection, leaving out the overhead from carrier or connection upkeep.

+ **Packets Sent/Packets Received** – How many packets went out and how many came in.

+ **Return Trip Time (Latency)** – The number of seconds a packet needed for a round trip.

### Replica Activity Profiler

The Replica Activity profiler shows you the amount of replica bandwidth your application consumes.

**To open the Replica Activity profiler**
+ Click the **Detailed Profiling Information** icon next to **Replica activity**.

At the top of the Replica Activity profiler detail view sit a pair of **Bytes Sent** and **Bytes Received** graphs, a toolbar to manage the display runs through the middle, and a table of replicas fills the bottom.

This view helps you learn how much bandwidth one entity consumes and what data gets synchronized in reaction to specific events on specific entities.

Replica activity comes with two main detail views: **Replica** and **Chunk Type**. It opens on **Replica**, but Profiler keeps track of whichever you picked last and reuses it the next time you open replica activity details.

### Using Replica View

Under replica view, the table reports how much data each replica consumed during a given frame.

**To change the view to Replica**
+  On the toolbar, choose **Replica**.

In the graphs above the toolbar, every replica shows up in its own assigned color. Replica view reports the following:
  + ** Bytes Sent** – Reports, for a given frame, the bandwidth in bytes the object sent.

+ **Bytes Received** – Reports, for a given frame, the bandwidth in bytes the object received.

**To display or hide an individual line in the graph**
+ Double-click the matching row in the tree.

The toolbar additionally provides these options:
  + **Hide All** – Conceals the line graphs for every replica in the table.

+ **Show All** – Reveals the line graphs for every replica in the table.

+ **Hide Selected** and **Show Selected** – Hold **Ctrl+click** to pick individual replicas in the table, then click **Hide Selected** or **Show Selected** to hide or reveal the graphs for the replicas you chose.

+ **Display Range** – Sets how many frames the graph shows, with the frame you've currently selected sitting in the middle. Use it to zoom into or out of the data.

**To display replica chunk details for a particular replica**
+ Click its details icon.

The graph plots the bytes sent and received for a replica chunk, data set, and RCP.

This details view lets you learn which replica chunk types a given replica draws on, how much data each of those chunk types consumes, and how much bandwidth individual data sets and RPCs use.

**Tip**
Click **Expand All** to lay out every replica chunk across all replicas, plus every data set and remote procedure call (RPC) inside each replica chunk.

**To use the Replica Activity profiler tree view**
+ Do one of the following:
  + Pick a row to light up its matching line in the graph.
  + Double-click a row to show or hide that row's graph.

The information on offer is:
  + **Display Name** – The debug name tied to the table's matching row.

+ **Sent Bytes** – The byte count sent for an item, counting everything its children sent.

+ **Received Bytes** – The byte count received by an item, counting everything its children received.

### Chunk Type View

Chunk type view tells you how much data each chunk type used over a given frame. It's handy for gauging how much information one system might be consuming across every entity.

**To change the view to Chunk Type**
+ On the toolbar of the main detail page for **Replica activity**, choose **Chunk Type**.

The chunk type view reports how much data one replica chunk type is consuming over a given frame.

**To inspect chunk type details**
+ Click the details icon for the chunk type.

The details window reveals which replicas draw on a chunk type's bandwidth, how much data they consume, and how much data the individual data sets and RPCs use.

As you did before, you can open up the items in the tree to view detailed information about each one.

## Providing Your Own Interpolation Logic for the Transform Component

### Providing Your Own Interpolation Logic for the Transform Component

A shared framework in C++ lets you supply your own interpolation logic for the Transform component. This topic walks you through writing your own interpolation mode using C++, serialization, and the Lumberyard Editor UI.

**Topics**
+ [Adding Your Interpolation Mode to the Lumberyard Editor UI](#network-providing-custom-interpolation-logic-lumberyard-editor-ui)
+ [Implementing Interpolation Logic in C++](#network-providing-custom-interpolation-logic-implementing-in-c)
+ [Rotation Interpolation](#network-providing-custom-interpolation-logic-rotation)

### Adding Your Interpolation Mode to the Lumberyard Editor UI

A good place to begin is the editor's user interface for the Transform component, specifically its interpolation options. The Transform component's **None** and **Linear** interpolation options, as they appear in the Entity Inspector, are shown in the image below.

Watching how those options are wired up in the code will help you see what you'll need to change to add options of your own.

Those **None** and **Linear** interpolation options in the Entity Inspector originate from the serialization in `AzToolsFramework:: TransformComponent:: Reflect`, the editor's variant of `TransformComponent`.

The related source code below can be found in the file `dev\Code\Framework\AzToolsFramework\AzToolsFramework\ToolsComponents\TransformComponent.cpp`.

```
    namespace AzToolsFramework
    {
        void TransformComponent::Reflect(AZ::ReflectContext* context)
        {
            // Reflect data for script, serialization, editing.
            if (AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(context))
            {
...
                if (AZ::EditContext* ptrEdit = serializeContext->GetEditContext())
                {
                    ptrEdit->Class<TransformComponent>("Transform", "Controls the placement of the entity in the world in 3d")->
...
                    ClassElement(AZ::Edit::ClassElements::Group, "Network Sync")->
                        Attribute(AZ::Edit::Attributes::AutoExpand, true)->

DataElement(AZ::Edit::UIHandlers::Default, &TransformComponent::m_netSyncEnabled, "Sync to replicas", "Sync to network replicas.")->
                        DataElement(AZ::Edit::UIHandlers::ComboBox, &TransformComponent::m_interpolatePosition,
                            "Position Interpolation", "Enable local interpolation of position.")->
                        EnumAttribute(AzFramework::InterpolationMode::NoInterpolation, "None")->
                        EnumAttribute(AzFramework::InterpolationMode::LinearInterpolation, "Linear")->

DataElement(AZ::Edit::UIHandlers::ComboBox, &TransformComponent::m_interpolateRotation,
                            "Rotation Interpolation", "Enable local interpolation of rotation.")->
                        EnumAttribute(AzFramework::InterpolationMode::NoInterpolation, "None")->
                        EnumAttribute(AzFramework::InterpolationMode::LinearInterpolation, "Linear");

...
                }
            }
...
        }
    }
```

A single line of code resembling the one below puts these options into Lumberyard Editor. It holds an enum value plus a string name for that value that surfaces in the editor. The reflection code that handles the position and rotation options looks much the same.

```
EnumAttribute(AzFramework::InterpolationMode::NoInterpolation,"None")->
```

`AzFramework:: InterpolationMode:: NoInterpolation` is an enum value out of the `AzFramework` namespace. The related source code lives in the file `dev\Code\Framework\AzFramework\AzFramework\Math\InterpolationSample.h`.

```
namespace AzFramework
{
    /**
    * Behavior types for smoothing of transform between network updates.
    */
    enum class InterpolationMode : AZ::u32
    {
        NoInterpolation,
        LinearInterpolation,
    };
}
```

Taking this as a model, you can introduce an enum value of your own. The example below names it `MyInterpolation`.

```
namespace AzFramework
{
    /**
    * Behavior types for smoothing of transform between network updates.
    */
    enum class InterpolationMode : AZ::u32
    {
        NoInterpolation,
        LinearInterpolation,
        MyInterpolation,          // <--- NEW CONTENT
    };
}
```

After that, revise `AzToolsFramework:: TransformComponent ::Reflect` along the lines of the example below.

```
 namespace AzToolsFramework
    {
        void TransformComponent::Reflect(AZ::ReflectContext* context)
        {
            // Reflect data for script, serialization, editing.
            if (AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(context))
            {
...

DataElement(AZ::Edit::UIHandlers::ComboBox, &TransformComponent::m_interpolatePosition,
                            "Position Interpolation", "Enable local interpolation of position.")->
                        EnumAttribute(AzFramework::InterpolationMode::NoInterpolation, "None")->
                        EnumAttribute(AzFramework::InterpolationMode::LinearInterpolation, "Linear")->
                        EnumAttribute(AzFramework::InterpolationMode::MyInterpolation, "My Mode")->           // <--- NEW CONTENT

...
                }
            }
        }
    }
```

### Implementing Interpolation Logic in C++

Now that your new option exists in Lumberyard Editor, you can write the code behind it.

The `AzToolsFramework:: TransformComponent` is just the component the editor relies on to build its game-component counterpart, `AzFramework:: TransformComponent`. Take a look at the `TransformComponent` class source below. It points out where the interpolation samples are stored and where the interpolated value is computed. The code resides in the file `dev\Code\Framework\AzFramework\AzFramework\Components\TransformComponent.h`.

```
namespace AzFramework
{
    class TransformComponent
        : public AZ::Component
        , public AZ::TransformBus::Handler
        , public AZ::TransformNotificationBus::Handler
        , public AZ::EntityBus::Handler
        , public AZ::TickBus::Handler
        , private AZ::TransformHierarchyInformationBus::Handler
        , public NetBindable
    {
...

private:

...
        void CreateTranslationSample();
        void CreateRotationSample();

AZStd::unique_ptr<Sample<AZ::Vector3>>    m_netTargetTranslation; // <--- Sample<> is the base templated class for all interpolation logic.
        AZStd::unique_ptr<Sample<AZ::Quaternion>> m_netTargetRotation;
        AZ::Vector3 m_netTargetScale;
...
    };
}   // namespace AZ
```

For all interpolation logic, `Sample<>` is the abstract base class. Note that it's kept generic so it can handle either vectors for position or quaternions for rotation. The `Sample` class source below comes from the file `dev\Code\Framework\AzFramework\AzFramework\Math\InterpolationSample.h`.

```
namespace AzFramework
{
    template<typename Value>
    class Sample
    {
    public:
        virtual ~Sample() = default;
        using TimeType = unsigned int;

Sample()
            : m_targetValue()
            , m_targetTimestamp(0)
            , m_previousValue()
            , m_previousTimestamp(0)
        {
        }

void SetNewTarget(Value newValue, TimeType timestamp)     // <---- Network stack provides you these values every time it gets them.
        {
            m_targetValue = newValue;
            m_targetTimestamp = timestamp;
        }

virtual Value GetInterpolatedValue(TimeType time) = 0;    // <---- Provide your own interpolation logic here.

Value GetTargetValue() const
        {
            return m_targetValue;
        }

TimeType GetTargetTimestamp() const
        {
            return m_targetTimestamp;
        }

protected:
        void SetPreviousValue(Value previousValue, TimeType previousTimestamp)
        {
            m_previousValue = previousValue;
            m_previousTimestamp = previousTimestamp;
        }

Value m_targetValue;
        TimeType m_targetTimestamp;

Value m_previousValue;
        TimeType m_previousTimestamp;
    };
}
```

Doing no interpolation whatsoever is the simplest case, and that code already comes written. You'll find it in the same file: `dev\Code\Framework\AzFramework\AzFramework\Math\InterpolationSample.h`.

```
template<typename T>
class UninterpolatedSample;

template<>
class UninterpolatedSample<AZ::Vector3> final
    : public Sample<AZ::Vector3>
{
public:
    AZ::Vector3 GetInterpolatedValue(TimeType /*time*/) override final
    {
        return GetTargetValue();
    }
};
```

The code below is a linear interpolation implementation that ships with Lumberyard (`dev\Code\Framework\AzFramework\AzFramework\Math\InterpolationSample.h`).

```
namespace AzFramework
{
    template<typename T>
    class LinearlyInterpolatedSample;

template<>
    class LinearlyInterpolatedSample<AZ::Vector3> final
        : public Sample<AZ::Vector3>
    {
    public:
        AZ::Vector3 GetInterpolatedValue(TimeType time) override final
        {
            AZ::Vector3 interpolatedValue = m_previousValue;
            if (m_targetTimestamp != 0)
            {
                if (m_targetTimestamp <= m_previousTimestamp || m_targetTimestamp <= time)
                {
                    interpolatedValue = m_targetValue;
                }
                else if (time > m_previousTimestamp)
                {
                    float t = float(time - m_previousTimestamp) / float(m_targetTimestamp - m_previousTimestamp);

// lerp translation
                    AZ::Vector3 deltaPos = t * (m_targetValue - m_previousValue);
                    interpolatedValue = m_previousValue + deltaPos;

AZ_Assert(interpolatedValue.IsFinite(), "interpolatedValue is not finite!");
                }
            }

SetPreviousValue(interpolatedValue, time);
            return interpolatedValue;
        }
    };
}
```

Below is an example of a finished implementation, `MyInterpolatedSample`, that interpolates vectors for position only.

```
namespace AzFramework
{
    template<typename T>
    class MyInterpolatedSample;

template<>
    class MyInterpolatedSample<AZ::Vector3> final
        : public Sample<AZ::Vector3>
    {
        ...
    }
}
```

The last thing to do is let `TransformComponent` select your class implementation, which you handle in the switch case statement inside `AzFramework:: TransformComponent:: CreateTranslationSample()`. That source code is in the file `dev\Code\Framework\AzFramework\AzFramework\Components\TransformComponent.cpp`.

```
void AzFramework::TransformComponent::CreateTranslationSample()
{
    switch(m_interpolatePosition)
    {
    case InterpolationMode::LinearInterpolation:
        m_netTargetTranslation = AZStd::make_unique<LinearlyInterpolatedSample<AZ::Vector3>>();
        break;
    case InterpolationMode::NoInterpolation:
    default:
        m_netTargetTranslation = AZStd::make_unique<UninterpolatedSample<AZ::Vector3>>();
        break;
    }
}
```

Add another case statement for your enum option. That option spins up an instance of your `MyInterpolationSample` class.

```
void AzFramework::TransformComponent::CreateTranslationSample()
{
    switch(m_interpolatePosition)
    {
    case InterpolationMode::MyInterpolation:                                                // <--- NEW CONTENT
        m_netTargetTranslation = AZStd::make_unique<MyInterpolatedSample<AZ::Vector3>>();   // <--- NEW CONTENT
        break;                                                                              // <--- NEW CONTENT
    case InterpolationMode::LinearInterpolation:
        m_netTargetTranslation = AZStd::make_unique<LinearlyInterpolatedSample<AZ::Vector3>>();
        break;
    case InterpolationMode::NoInterpolation:
    default:
        m_netTargetTranslation = AZStd::make_unique<UninterpolatedSample<AZ::Vector3>>();
        break;
    }
}
```

And that's all there is to it. You can now choose your new option in the Entity Inspector, and your custom interpolation logic takes over.

### Rotation Interpolation

The example above covered supplying your own position interpolation. Rotation interpolation works much the same way, save for a few small differences:
+ You need to supply a template implementation of `MyInterpolationSample<Quaternion>`.
+ You need to write comparable code in `AzFramework:: TransformComponent:: CreateRotationSample()` rather than in `::CreateTranslationSample()`.
+ Where the interpolation options live, the `AzToolsFramework:: TransformComponent` keeps a separate definition for rotation interpolation.
