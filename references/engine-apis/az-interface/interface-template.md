# AZ::Interface: AZ::Interface, AZ::Interface&lt;T&gt;

<a id="source-azinterface"></a> <a id="source-azinterface-1"></a>

Use the `AZ::Interface<T>` template class to stand up global or application-lifetime message request buses serving systems of `type T`. This template class exists to provide access to registered singletons across module boundaries. Here, a singleton means an instance of a type that inherits `AZ::Interface::Registrar`. Once that singleton instance is registered, code implemented on the instance lets you reach the environment variables. You can also make edits to the environment variables that the rest of your game's components can see.

The common case for `AZ::Interface` is calling, from one component, into the methods of a core system — the renderer or the console, for example.

A system here means an instance of a class that takes in the `Registrar` method from `AZ::Interface`. Whatever you register with `AZ::Interface` is designed to take the place of those global or application-lifetime request buses that today are built on EBus. Several benefits flow from this newer system, among them vastly better performance plus compatibility with the standard IDE code autocomplete features.

**Note**
*Systems*, the way the word is meant here, are core parts of the Lumberyard game engine. Examples run from the renderer and the console to the audio system, the input system, and the AI pathfinding system. With `AZ::Interface`, reaching these systems happens through this simplified syntax:
 `AZ::Interface<{system-interface-here}>->Get()->PerformCommand`
For example, `AZ::Interface<IAudio>->Get()->PlaySound();`
That very syntax also powers cross-system behaviors for console functors (cfuncs) you've declared with [AZ::Console](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-console.md).

Stacked against a single-handler EBus, `AZ::Interface<T>` delivers several worthwhile gains, among them:
+ Better performance. Getting to the singleton amounts to a virtual function call the compiler can often even de-virtualize, in place of a lock / list iterate / function dispatch that terminates in a virtual call.
+ Improved debuggability. Under the hood `AZ::Interface` is little more than an `AZ::Environment` variable wrapper that makes extensible singletons within the Lumberyard engine possible.
+ It plays nicely with the code-autocomplete feature in both Visual Studio 2017 and Visual Studio 2019.

Defined as the C++ template `template <T>`, `AZ::Interface` resides in this header: `%INSTALL-ROOT%dev\Code\Framework\AzCore\AzCore\Interface\Interface.h`

**Using AZ::Interface**
Registering a singleton thread for a given system with `AZ::Interface` runs as follows
+ For registration, grab a raw interface pointer aimed at a `type T` class instance. Assume the registered system sticks around longer than any references you've cached.
+ At initialization time, register the system with the interface by calling `Register()` on the reference to it.
+ Wait. On a successful registration, an `AZ::Environment` (which holds your game's environment variables) is successfully attached and stands ready to receive messages updating the environment variables.

Tearing a system back out is done by invoking `Unregister()` against `AZ::Interface`.

`AZ::Interface` defines the following static methods:
+ `static void Register(T* type)` — Registers an instance of `type T` to `AZ::Interface`.
+ `static void Unregister(T* type)` — Deregisters an instance of `type T` from `AZ::Interface`.
+ `static T* Get() `— Gets a reference to an instance of `type T` that is registered with `AZ::Interface`.

There's also a helper class, `Registrar`, that hooks registration into the `AZ::Interface` class constructor and deregistration into its destructor.

```
/**
         * A helper utility RAII mixin class that will register / unregister within the constructor / destructor, respectively.
         *
         * Example Usage:
         * @code{.cpp}
         *      class System
         *          : public Interface<ISystem>::Registrar
         *      {
         *      };
         * @endcode
         */
        class Registrar
            : public T
        {
        public:
            Registrar();
            virtual ~Registrar();
        };
```

For the most part, you use `Registrar` rather than implementing registration directly.
