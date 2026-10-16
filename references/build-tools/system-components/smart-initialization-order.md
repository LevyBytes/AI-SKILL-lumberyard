# System Components: System Components, Smart Initialization Order, Easily Configurable Components, Writing System Components

<a id="source-system-components"></a> <a id="source-system-components-1"></a> <a id="source-smart-initialization-order"></a> <a id="source-easily-configurable-components"></a> <a id="source-writing-system-components"></a>

A conventional game engine teems with singleton classes, each one in charge of a major system. Lumberyard instead builds those singletons atop the very [component entity system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-intro.md) that drives gameplay entities. When an application launches, a *system entity* gets created, and whatever components hang off it are termed *system components*. That entity's ID is forever `AZ::SystemEntityId (0)`.

Building your singletons as Lumberyard system components puts a powerful suite of complementary technologies at your fingertips, letting you solve problems along established patterns. This topic covers system components in detail.

### Smart Initialization Order

The bigger a game engine gets, the more singleton classes it tends to spawn. Often one such singleton has to talk to others to do its job. That makes the sequence in which singletons initialize enormously important. Lumberyard's answer is to build the singletons as components.

A component can declare the services it provides and the services it depends on. As components activate, they're sorted by these declared dependencies, which ensures proper initialization order.

In the example below are two components whose initialization sequence Lumberyard has worked out.

```
class AssetDatabaseComponent : public Component
{
    ...
    
    static void GetProvidedServices(ComponentDescriptor::DependencyArrayType& provided)
    {
        provided.push_back(AZ_CRC("AssetDatabaseService"));
    }
    
    ...
};

class AssetCatalogComponent : public AZ::Component
{
    ...
    static void GetRequiredServices(AZ::ComponentDescriptor::DependencyArrayType& required)
    {
        required.push_back(AZ_CRC("AssetDatabaseService"));
    }
    ...
};
```

Here's what the example reveals:
+ `AssetDatabaseComponent` is activated ahead of `AssetCatalogComponent`.
+ Within the `AssetDatabaseComponent` class, the `GetProvidedServices` function shows the class offers a service called `AssetDatabaseService`.
+ Within the `AssetCatalogComponent` class, the `GetRequiredServices` function shows `AssetCatalogComponent` leans on `AssetDatabaseService`. Lumberyard picks up on that dependency and orders the initialization to match.

For more on the initialization order of components, see [The AZ Bootstrapping Process](../the-az-bootstrapping-process.md).

### Easily Configurable Components

Frequently a singleton carries settings worth tuning game by game. Trouble is, a low-level singleton may struggle to get at configuration data while the system that processes that data is still down. For that reason such low-level singletons tend to lean on bare-bones sources — command line parsers or `.ini` files, say.

A system component, by contrast, can expose its configuration via [AZ reflection](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-reflect-component.md). Tapping that capability, the [Advanced Settings dialog box in the Project Configurator](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-system-entities-configuring.md) lets you set up each system component on a game-by-game basis. The Project Configurator emits an [application descriptor file](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-system-entities-configuring.md#az-module-system-entities-configuring-app-descriptor-files) carrying every system component's settings; that file then bootstraps the application and readies each component ahead of activation. It's the identical machinery the **[Entity Inspector](../../components/entity-inspector.md)** uses to configure gameplay entities inside Lumberyard Editor.

For more, see [Configuring System Entities](../configuring-system-entities/overview.md).

### Writing System Components

Flagging a component as a system component instead of a gameplay one comes down to one thing: while reflecting to the `EditContext`, give the `AppearsInAddComponentMenu` field a value of `System`.

In the example code below, `MemoryComponent` gets tagged as a system component.

```
void MemoryComponent::Reflect(ReflectContext* context)
{
    if (SerializeContext* serializeContext = azrtti_cast<SerializeContext*>(context))
    {
        ...
        if (EditContext* editContext = serializeContext->GetEditContext())
        {
            editContext->Class<MemoryComponent>("Memory System", "Manages memory allocators")
                ->ClassElement(AZ::Edit::ClassElements::EditorData, "")
                    ->Attribute(AZ::Edit::Attributes::AppearsInAddComponentMenu, AZ_CRC("System"))
                ...
        }
    }
}
```

For more on writing system components, see [Creating System Components](../../components/creating-system-components/creating-a-system-component-in-a-gem.md).
