# Defining and Using Component Services: Defining and Using Component Services

<a id="source-defining-and-using-component-services"></a> <a id="source-defining-and-using-component-services-1"></a>

A component may, if it chooses, declare the services it provides, conflicts with, depends on, or requires. This service declaration is how you express the relationships between components when you author one. The component entity system reads that list to decide when components are conditionally added or removed, both at edit time and at run time. The declaration also fixes the order in which an entity's components are activated. In particular, any component supplying a service that another component depends on is activated ahead of it.

A sample service declaration is shown below.

```
static void GetProvidedServices(AZ::ComponentDescriptor::DependencyArrayType& provided)
{
      provided.push_back(AZ_CRC("ProvidedService"));
      provided.push_back(AZ_CRC("AnotherProvidedService"));
}

static void GetRequiredServices(AZ::ComponentDescriptor::DependencyArrayType& required)
{
      required.push_back(AZ_CRC("RequiredService"));
      required.push_back(AZ_CRC("AnotherRequiredService"));
}

static void GetIncompatibleServices(AZ::ComponentDescriptor::DependencyArrayType& incompatible)
{
      incompatible.push_back(AZ_CRC("IncompatibleService"));
}

static void GetDependentServices(AZ::ComponentDescriptor::DependencyArrayType& dependent)
{
      dependent.push_back(AZ_CRC("DependentOnService"));
}
```

**ProvidedService** – Names a service the component makes available. A `TransformComponent`, for example, might offer a `TransformService` that in turn supplies location data.

**RequiredService** – Names a service the component must have. Whatever components supply those required services are guaranteed to be present and active ahead of this component's activation. An audio component, say, may need to know its position and so require a `TransformService`. Because of that, the audio component can only go onto entities that already carry the component supplying `TransformService`.

**DependentService** – Names a service the component leans on but does not strictly require. The component entity system makes sure that components providing dependent services activate before the component itself does. For instance, an audio component might depend on the `physics` component. Where the entity has physics, the audio component can ask the `physics` component for physical material data. Even so, the audio component does not insist that physics be present.

**IncompatibleService** – Names a service that cannot coexist with the component. Consider these examples:
+ An entity is allowed only a single type of collider. So the `PrimitiveColliderService` declares the `MeshColliderService` as incompatible with it, and the reverse holds too.
+ You get the same result if two collider components each provide the `ColliderService` themselves and therefore declare `ColliderService` incompatible. Flagging a component as incompatible with `ColliderService` guarantees no other component carrying that same service joins the entity.
+ A common use of the `IncompatibleService` declaration is to enforce that an entity cannot hold more than one of the same component.
