# Exposing Custom Components to Track View for Animation: Reflect component properties and configure Track View units, Viewing the Result

<a id="source-viewing-the-result"></a>

1.

**Reflect your component**

Through the edit context and behavior contexts, reflect the component's class, its request event bus, and the setter and getter methods. The setter and getter methods you reflect here are what **Track View** calls to read and write the values of your animated property. On top of that, reflect a `VirtualProperty` declaration so that **Track View** knows your component supports animation.

```
   /*static*/ void ImaginaryTargetComponent::Reflect(AZ::ReflectContext* context)
   {
       AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(context);
       
       if (serializeContext)
       {
           serializeContext->Class<ImaginaryTargetComponent, AzToolsFramework::Components::EditorComponentBase>()
               ->Version(0)
               ->Field("ImaginaryPosition", &ImaginaryTargetComponent::m_imaginaryPosition);
   
           AZ::EditContext* editContext = serializeContext->GetEditContext();
           if (editContext)
           {
               editContext->Class<ImaginaryTargetComponent>("ImaginaryTarget", "A Code Sample enabling Track View Animation")
                   ->ClassElement(AZ::Edit::ClassElements::EditorData, "")
                       ->Attribute(AZ::Edit::Attributes::Category, "Game")
                       ->Attribute(AZ::Edit::Attributes::AppearsInAddComponentMenu, AZ_CRC("Game", 0x232b318c))
                   ->DataElement(0, &ImaginaryTargetComponent::m_imaginaryPosition, "Imaginary Target Pos", "Imaginary Target Position")
                   ;
           }
       }
   
       AZ::BehaviorContext* behaviorContext = azrtti_cast<AZ::BehaviorContext*>(context);
       if (behaviorContext)
       {
           // Reflect the setter and getter methods and create a virtual property that refers to them.
           behaviorContext->EBus<ImaginaryTargetComponentRequestBus>("ImaginaryTargetRequestBus")
               ->Event("GetImaginaryTargetPosition", &ImaginaryTargetComponentRequestBus::Events::GetImaginaryTargetPosition)
               ->Event("SetImaginaryTargetPosition", &ImaginaryTargetComponentRequestBus::Events::SetImaginaryTargetPosition)
               ->VirtualProperty("ImaginaryPosition", "GetImaginaryTargetPosition", "SetImaginaryTargetPosition");
   
           // Attach the "ImaginaryTargetRequestBus" EBus that you reflected to the behavior context of the ImaginaryTargetComponent class.
           behaviorContext->Class<ImaginaryTargetComponent>()->RequestBus("ImaginaryTargetRequestBus");
       }       
   }
```

1.

**(Optional) Place Unit Attributes on Getters**

How the **Track View** interface presents itself hinges on the data type shared by the getter and setter. Because the earlier sample relies on `AZ::Vector3`, **Track View** builds a combined `x,y,z` track from that property. If instead the getter and setters worked with a `bool`, **Track View** would build a Boolean track. The type alone is enough for most animatable properties. In certain situations, though, you may need to assign units to a reflected property. Say your property's `AZ::Vector3` stands for a color: then you must attach an attribute to the reflection of the getter event, which tells **Track View** to bring up a color picker for that property. Given a property named `ImaginaryTargetColor` whose getter event is `GetImaginaryTargetColor`, write reflection code along these lines:

```
   ->Event("GetImaginaryTargetColor", &ImaginaryTargetComponentRequestBus::Events::GetImaginaryTargetColor)
       ->Attribute("Units", AZ::Edit::Attributes:: PropertyUnits8BitColor)
```

With that, **Track View** switches to a color track for the property, as shown in the image below.
![Color picker in Track View]

You will find additional units inside the file `dev\Code\Framework\AZCore\AZCore\Serialization\EditContextConstants.inl`. At Lumberyard release 1.8, the available units are these.

```
   const static AZ::Crc32 PropertyUnitsRadian = AZ_CRC("Radians");
   const static AZ::Crc32 PropertyUnits8BitColor = AZ_CRC("8BitColor");
```

For an angular parameter expressed in radians that you would like **Track View** to display as degrees in its interface, apply `AZ::Crc32 PropertyUnitsRadian`.

### Viewing the Result

At this point you can inspect how the example component and its property show up in both the **Entity Inspector** and the Track View.

In the **Entity Inspector** image that follows, `EditContext` reflection has surfaced the **ImaginaryTarget** component together with its **Imaginary Target Pos** property.

![ImaginaryTarget component in Entity Inspector]

In the **Track View** image that follows, `BehaviorContext` reflection has surfaced the **ImaginaryTarget** component along with the **ImaginaryPosition** track derived from the matching virtual property.

![ImaginaryTarget component in the Track View]


Prerequisites: [owning Exposing Custom Components to Track View for Animation context](exposing-a-custom-component-example.md), [coupled procedure, setup or caveats 116–184](exposing-a-custom-component-example.md).
