# Creating EventData Types: Creating EventData Types

<a id="source-creating-eventdata-types"></a> <a id="source-creating-eventdata-types-1"></a>

`EventData` types can be authored either inside a standalone gem or right within a game project's code. A single parameterized motion event may hold more than one `EventData` object, which lets users bind any number of `EventData` objects to one event.

The `EMotionFX::EventData` class lays out a collection of parameters and values dispatched whenever an event fires. Serving as the base for every event data type, the `EventData` class sits at the root. The complete source lives in the `lumberyard_version\dev\Gems\EMotionFX\Code\EMotionFX\Source\EventData.*` files.

**To create an EventData type**

1. Based on the criteria below, derive a subclass from either the `EventData` class or the `EventDataSyncable` class:
   + For general-purpose parameters, subclass the `EventData` type.
   + For parameters for the sync track, use the `EventDataSyncable` class. These parameters are for synchronizing blended motions.

In the snippet below, the `EventDataSyncable` class is subclassed to build a `LeftFootEvent` standing in for a left footstep.

```
   class LeftFootEvent final
       : public EMotionFX::EventDataSyncable
   {
   public:
       AZ_RTTI(LeftFootEvent, "{117454DC-0675-483E-843E-841C57A4354D}", EventDataSyncable);
   
       LeftFootEvent() = default;
   ...
```

1. Provide an implementation of the `Equal` function in the subclass. The `Equal` function checks whether a pair of `EventData` instances match and drives the deduplication of `EventData` instances.

The sample below tests whether the incoming `EventData` happens to be a `LeftFootEvent`.

```
   bool Equal(const EventData& rhs, const bool /*ignoreEmptyFields*/) const override
   {
       // All LeftFootEvents are equal.
       const LeftFootEvent* rhsEvent = azrtti_cast<const LeftFootEvent*>(&rhs);
       return rhsEvent != nullptr;
   }
```

For more information about the `Equal` function, see [More About the Equal Function](example.md).

1. Provide a `Reflect` method that reflects the type into the [Serialization Context](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-reflection-serialization-context.md) and [Edit Context](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-reflection-edit-context.md) contexts.

As you reflect the event into the edit context, attach the `Creatable` attribute to `ClassElement`. Doing so surfaces the `EventData` type in the Animation Editor's **Motion Events** tab, letting users pick it.

The code below reflects the `LeftFootEvent` into both the serialize and edit contexts.

```
   ...
   static void Reflect(AZ::ReflectContext* context)
   {
       AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(context);
       if (!serializeContext) return;
   
       serializeContext->Class<LeftFootEvent, EventDataSyncable>()->Version(1);
   
       AZ::EditContext* editContext = serializeContext->GetEditContext();
       if (!editContext) return;
   
       editContext->Class<LeftFootEvent>("LeftFootEvent", "")
           ->ClassElement(AZ::Edit::ClassElements::EditorData, "")
               ->Attribute(AZ::Edit::Attributes::AutoExpand, true)
               ->Attribute(AZ::Edit::Attributes::Visibility, AZ::Edit::PropertyVisibility::ShowChildrenOnly)
               ->Attribute(AZ_CRC("Creatable", 0x47bff8c4), true);
   }
   ...
```

1. To attach the event to a motion, call the `FindOrCreateEventData` template, which takes any subclass of `EventData`.

```
   ...
   auto footstepData = GetEMotionFX().GetEventManager()->FindOrCreateEventData<LeftFootEvent>();
   motion->GetEventTable()->FindTrackByName("Sound")->AddEvent(0.2f, footstepData);
   ...
```
