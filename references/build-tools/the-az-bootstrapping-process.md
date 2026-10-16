# The AZ Bootstrapping Process

<a id="source-the-az-bootstrapping-process-gems-and-az-modules-parts-of-an-az-module-explained-system-components"></a> <a id="source-overview"></a> <a id="source-the-az-bootstrapping-process"></a> <a id="source-the-az-bootstrapping-process-1"></a>

An AZ framework application brings its modules up from the dynamic libraries named in the [application descriptor file](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-system-entities-configuring.md#az-module-system-entities-configuring-app-descriptor-files), plus the static libraries referenced out of the `CreateStaticModules()` function.

As an `AzFramework::Application` starts, events unfold in this order:

1.  The executable starts.

1.  The `AzFramework::Application` class is initialized. It receives a path to an application descriptor file along with a pointer to a function that will build the `AZ::Modules` from static libraries.

1.  The application bootstraps only as far as it needs to in order to parse the application descriptor file.

1.  Out of that descriptor file come the memory allocator settings and the roster of dynamic libraries to load. Lumberyard, at this point, still can't pull the system entity from the file.

1.  Whatever systems were bootstrapped get torn down by Lumberyard, reconfigured against the settings it just read, and stood back up.

1.  Every dynamic library gets loaded.

1.  For each dynamic library, its `InitializeDynamicModule()` function fires, binding the DLL to the global `AZ::Environment`.

1.  Per static library, an `AZ::Module` instance gets constructed via the function pointer that came in back at step 2.

1.  Per dynamic library, the `CreateModuleClass()` function constructs its `AZ::Module` instance.

1.  For every AZ module, `RegisterComponentDescriptors()` runs. The application now grasps how to serialize whatever components a library defines.

1.  A second read of the descriptor file follows, this one extracting the system entity together with its components and their settings.

1.  For every AZ module, `GetRequiredSystemComponents()` runs. Whatever components the system entity lacks are added.

1.  The system entity is activated, and every one of its system components is activated in the proper order.

By this point initialization is complete and the game is running.
