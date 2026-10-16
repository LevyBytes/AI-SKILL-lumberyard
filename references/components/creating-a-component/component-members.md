# Creating a Component: Component Members

<a id="source-component-members"></a>

A component is made up of these required and optional members:

AZ::Component
`AZ::Component` has to appear somewhere in every component's inheritance ancestry. Non-editor components usually derive straight from `AZ::Component`, like so:

```
class MyComponent 
      : public AZ::Component
```
You're also free to build your own component class hierarchies.

`AZ_COMPONENT` Macro
Every component has to declare the `AZ_COMPONENT` macro inside its class definition. The macro takes two arguments:

1. The component type name.

1. A unique UUID. Any UUID generator will do. Visual Studio offers one under **Tools**, **Create GUID** — choose the **Registry Format** setting, then copy and paste the generated value.
Here's a sample `AZ_COMPONENT` macro:

```
AZ_COMPONENT(MyComponent, "{0C09F774-DECA-40C4-8B54-3A93033EC381}", AZ::Component);
```

AZ::Component Functions
To shape a component's behavior, you typically override three `AZ::Component` functions: `Init`, `Activate`, and `Deactivate`:

```
void Init() override       {}
void Activate() override   {}
void Deactivate() override {}
```
Here's what each one does:
Init()
(Optional) Runs just once per entity. Keep its construction or setup work to a minimum, since activation might be a long way off. A key best practice is holding your component's CPU and memory cost down while it sits inactive.
Activate()
(Required) Fires as the owning entity activates. The system only calls your component's `Activate()` once every dependent or required service is in place, and always after the components it depends on. Since an entity's component lineup never shifts while the entity is active, caching pointers or references to other components on the entity is safe when performance matters.
Deactivate()
(Required) Fires as the owning entity deactivates. Deactivation runs in the opposite order of activation, so your component goes down before the ones it depends on. As a best practice, see that your component shrinks back to a minimal footprint on deactivation — generally, deactivation should mirror activation.
Destruction doesn't automatically come after deactivation. An entity can be deactivated and then reactivated without ever being destroyed, so make sure your components handle that efficiently. That said, when you do destroy an entity, Lumberyard guarantees your `Deactivate()` runs first, so write your components with that in mind.

Reflect()
(Required) Every component is an AZ reflected class. Because each one must be serializable and editable, it has to carry a `Reflect()` function, as shown here:

```
// Required Reflect function.
static void Reflect(AZ::ReflectContext* context);
```
See Reflecting a Component for Serialization and Editing for more.

Logical Services
(Optional) A component can declare whatever mix of logical services it provides, depends on, requires, or clashes with. Define those logical services with these functions:

```
// Optional functions for defining provided and dependent services.
static void GetProvidedServices(AZ::ComponentDescriptor::DependencyArrayType& provided);
static void GetDependentServices(AZ::ComponentDescriptor::DependencyArrayType& dependent);
static void GetRequiredServices(AZ::ComponentDescriptor::DependencyArrayType& required);
static void GetIncompatibleServices(AZ::ComponentDescriptor::DependencyArrayType& incompatible);
```


Prerequisites: [owning section or bus context](component-example.md).
