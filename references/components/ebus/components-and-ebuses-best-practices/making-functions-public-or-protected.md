# Components and EBuses: Best Practices: Making Functions Public or Protected, Additional Resources

<a id="source-making-functions-public-or-protected"></a> <a id="source-additional-resources"></a>

Weigh the following when choosing between public and private functions.
+ Keep your bus functions `public` when they form the public interface of your class. Though it is frowned upon, nothing in Lumberyard stops users from grabbing direct pointers to components and calling functions on them straight away. Making your useful functions public is how you steer them away from that. As an example, `MyComponent` would generally implement the functions from `MyComponentRequestBus` as public.
+ Keep your bus functions `protected` when they hold the internal mechanics of your class. For instance, how your component reacts to the `TransformNotificationBus::OnTransformChanged` event is almost certainly a private implementation detail.

### Additional Resources

To dig deeper into components and EBuses, turn to the resources below.
+ For examples of EBus usage, see [Usage and Examples](../cpp-examples/declaring-an-ebus.md).
+ For in-depth information about EBuses, including conceptual diagrams, see [Event Buses in Depth](../event-buses-in-depth/bus-configurations.md).
+ For questions and answers regarding best practices for components and EBuses, see [Components and EBuses: Questions and Answers](../components-and-ebuses-questions-and-answers.md).
+ For C++ API reference documentation on the core EBus code, see the [EBus API Reference] in the [Amazon Lumberyard C++ API Reference].

Prerequisites: [owning section or bus context](ebus-names.md).
