# Exposing Custom Components to Track View for Animation: Exposing Custom Components to Track View for Animation, Exposing a Custom Component: Example

<a id="source-exposing-custom-components-to-track-view-for-animation"></a> <a id="source-exposing-custom-components-to-track-view-for-animation-1"></a> <a id="source-exposing-a-custom-component-example"></a>

So that custom components show up in cinematic cut scenes and in movies that are rendered to disk, their animatable properties must be surfaced to Lumberyard's Track View and the **Entity Inspector**. Surfacing a custom component together with its properties takes three steps:

1. On one of the component's request event buses, add getter and setter methods for the property you want animated.

1. Provide the getter and setter request handlers inside your component.

1. Reflect the component to both the edit context and the behavior context. Reflecting to the edit context surfaces the component in the **Entity Inspector**, while reflecting to the behavior context surfaces it in the Track View.

### Exposing a Custom Component: Example

For this walkthrough, assume a custom component named `ImaginaryTargetComponent` already exists. That component carries a `Vector3` property named `ImaginaryPosition` that you intend to animate inside **Track View**. The component also already has a request bus named `ImaginaryTargetComponentBus`. The walkthrough takes for granted that you already know how to program event buses and the component handlers that go with them. For details, refer to [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md) and [Creating a Component](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-create-component.md).

**To expose a custom component to Track View**

1.

**Create getter and setter methods**

For every property you need one method to read its current value and one to write it. Achieve this by placing setter and getter methods on one of the component's request buses. Afterward, reflect those methods to the behavior context as part of how the component class itself is reflected.

In the sample below, setter and getter requests are added to the `ImaginaryTargetComponentRequestBus`.

```
   /*!
   * ImaginaryTargetComponentRequests EBus Interface
   * Messages serviced by ImaginaryTargetComponents.
   */
   class ImaginaryTargetComponentRequests
       : public AZ::ComponentBus
   {
   public:
   
       // EBusTraits overrides - Application is a singleton.
       // Only one component on an entity can implement the events.
       static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Single;
   
       // Getter/Setter methods for ImaginaryTargetPosition.
       virtual AZ::Vector3 GetImaginaryTargetPosition() = 0;
       virtual void SetImaginaryTargetPosition(const AZ::Vector3& newPosition) = 0;
   };
   using ImaginaryTargetComponentRequestBus = AZ::EBus<ImaginaryTargetComponentRequests>;
```

1.

**Implement handlers in your component**

Inside your component, supply handlers for the setter and getter requests you declared back in the first step, like the sample that follows.

```
   class ImaginaryTargetComponent
       : public AzToolsFramework::Components::EditorComponentBase
       , public LmbrCentral::ImaginaryTargetComponentRequestBus::Handler
   {
   
   public:
       AZ_EDITOR_COMPONENT(ImaginaryTargetComponent, "{4491D282-C120-4B2E-BC63-AC86296956A2}");
   
       ImaginaryTargetComponent() : m_imaginaryPosition(.0f) {};
   
       // ImaginaryTargetComponentRequestBus::Handler implementation.
   
       // Implementations for Getter/Setter methods for ImaginaryTargetPosition.
       // Presumably these would be used for something useful; this example just
       // stores and returns the value.
       AZ::Vector3 GetImaginaryTargetPosition() override { return m_imaginaryPosition; }
       void SetImaginaryTargetPosition(const AZ::Vector3& newPosition) override { m_imaginaryPosition = newPosition; }
   
   protected:
       // Required Reflect function.
       static void Reflect(AZ::ReflectContext* context);
   
   private:
       AZ::Vector3 m_imaginaryPosition;
   };
```


Prerequisites: [coupled procedure, setup or caveats 185–251](reflect-component-properties-and-configure-track-view-units.md).
