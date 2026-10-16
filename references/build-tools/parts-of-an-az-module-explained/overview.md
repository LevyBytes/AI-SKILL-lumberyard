# Parts of an AZ Module, Explained: Parts of an AZ Module, Explained

<a id="source-parts-of-an-az-module-explained"></a> <a id="source-parts-of-an-az-module-explained-1"></a>

Three key pieces make up an AZ module: a class deriving from `AZ::Module`, a system component class, and one or more event buses that face outward.

What this page walks through is how a module initializes, how system components serve as singletons, the way EBus calls reach that singleton, and how you invoke the module externally after it's built.
