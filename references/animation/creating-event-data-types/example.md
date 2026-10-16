# Creating EventData Types: Example, More About the Equal Function, Synchronizing Blended Motions

<a id="source-example"></a> <a id="source-more-about-the-equal-function"></a> <a id="source-synchronizing-blended-motions"></a>

The sample below presents the finished `LeftFootEvent` example `EventData` subclass together with the code that attaches the event to a motion.

```
class LeftFootEvent final
    : public EMotionFX::EventDataSyncable
{
public:
    AZ_RTTI(LeftFootEvent, "{117454DC-0675-483E-843E-841C57A4354D}", EventDataSyncable);

    LeftFootEvent() = default;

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

    bool Equal(const EventData& rhs, const bool /*ignoreEmptyFields*/) const override
    {
        // all LeftFootEvents are equal
        const LeftFootEvent* rhsEvent = azrtti_cast<const LeftFootEvent*>(&rhs);
        return rhsEvent != nullptr;
    }

    size_t HashForSyncing(bool isMirror) const override { return isMirror ? 1 : 0; }

protected:
    LeftFootEvent(const size_t /*hash*/) : LeftFootEvent() {}
};

auto footstepData = GetEMotionFX().GetEventManager()->FindOrCreateEventData<LeftFootEvent>();
motion->GetEventTable()->FindTrackByName("Sound")->AddEvent(0.2f, footstepData);
```

### More About the Equal Function

Whether two `EventData` instances are equal is what the `Equal` function determines.

**Syntax**

```
virtual bool Equal(const EventData& rhs, bool ignoreEmptyFields = false) const = 0;
```

EMotion FX leans on the `Equal` method to strip duplicate instances of `EventData` subclasses. The `AnimGraphMotionCondition` class draws on it too, for its motion event matching logic.

While Event Manager pulls in a `.motion` file and deserializes its event-track motion events, `EventManager::FindOrCreateEventData` runs over each `EventData` instance.

The `EventManager` keeps a roster of the `EventData` instances currently in use and tries to locate one for which calling `Equal(loadedEventData)` comes back true. Once the `EventManager` turns up an equal `EventData` instance, it throws away the duplicate.

Whenever `AnimGraphMotionCondition` evaluates a motion event, `AnimGraphMotionCondition::TestCondition` invokes the `Equal` method with `ignoreEmptyFields` set to `true`. Setting `ignoreEmptyFields` allows partial matching across `EventData` instances. Should one field hold a string, for instance, and that string is empty in the condition, then any value in that field counts as a match.

### Synchronizing Blended Motions

Building on the base `EventData` class, the `EMotionFX::EventDataSyncable` class adds capabilities that enable events driving motion synchronization behavior. Reach for the `EventDataSyncable` class when you need parameters for synchronizing blended motions. It invokes `HashForSyncing` against the sync tracks of two separate motions, weighs the outcomes, and turns up events that match on their hash value.

For source code, see `lumberyard_version\dev\Gems\EMotionFX\Code\EMotionFX\Source\EventDataSyncable.*`.


Prerequisites: [owning Creating EventData Types context](overview.md).
