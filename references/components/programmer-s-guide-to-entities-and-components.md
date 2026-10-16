# Programmer's Guide to Entities and Components: Programmer's Guide to Entities and Components

<a id="source-programmers-guide-to-entities-and-components"></a> <a id="source-programmers-guide-to-entities-and-components-1"></a>

For engine and game programmers alike, this guide lays out examples and best practices for authoring and reflecting your own C++ Lumberyard components.

To learn how the component entity system works inside Lumberyard Editor, see [Working with component entities](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-intro.md).

For C++ API reference documentation on the component entity system, see the [Amazon Lumberyard C++ API Reference].

For both game objects and systems, Lumberyard leans on a lightweight entity/component design known as the component entity system. A Lumberyard entity amounts to nothing more than an ID plus a bag of components. On their own they carry no behavior. The model Lumberyard uses is fine-grained: each component is meant to deliver one independent piece of functionality, and a game object is meant to be assembled from one or more entities with a host of components hung on each. To talk to one another, Lumberyard components use a messaging system called EBuses. Rather than have a component hold references to other entities or their components, Lumberyard wants you to go through EBuses.

The lifecycle of a Lumberyard component is simple. Activating an entity calls `Activate()` on every one of its components. Deactivating the entity calls `Deactivate()` on every one of them. Inside `Activate()` a component readies itself, hooks into EBuses, and either allocates resources or asks for assets. Inside `Deactivate()` a component ought to free every resource and unhook from every EBus. After deactivation a component should be fully idle, sitting in roughly the same state it held right after `Init()` ran. `Init()` fires only once and gives a component the chance to set up its internal state.

**Note**
Across its lifetime a component may be activated and deactivated repeatedly before it is finally destroyed. It might, for instance, be deactivated briefly while it is streamed out.

Whatever API operations a component has left should come from the EBus it implements.

Components are allowed to depend on services. Such services tend to map one-to-one onto EBuses. Once a component states that it depends on (requires) a service, any entity carrying that component must also carry a component supplying the required services.

Activation always proceeds in dependency order. Because of that, a component can safely assume that the services it requires are in place by the time it activates.

An entity is never permitted to sit in a state where one of its component dependencies is absent, not even while authoring. Within Lumberyard's editing tools, that translates to pulling any component whose dependencies are missing off the entity and parking it in a temporary list. Once all of the component's dependencies are present again, the component is put back on the entity.

**Topics**
+ [Creating a Component](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-create-component.md)
+ [Registering Your Component](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-pg-registering-your-component.md)
+ [Reflecting a Component for Serialization and Editing](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-reflect-component.md)
+ [Defining and Using Component Services](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-pg-defining-using-component-services.md)
+ [Editor Components](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-pg-editor-components.md)
+ [Creating System Components](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-pg-creating-system-components.md)
+ [Programmer's Guide to Component Mode](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/working-with-component-mode-programmatically.md)
+ [Components and EBuses](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-pg-components-and-ebuses.md)
+ [Tick Bus and Components](tick-bus-and-components/overview.md)
+ [Exposing Custom Components to Track View for Animation](exposing-custom-components-to-track-view-for-animation/exposing-a-custom-component-example.md)
+ [Components and EBuses: Best Practices](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-pg-components-ebuses-best-practices.md)
