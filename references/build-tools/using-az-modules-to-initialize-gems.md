# Using AZ Modules to Initialize Gems

<a id="source-using-az-modules-to-initialize-gems"></a> <a id="source-using-az-modules-to-initialize-gems-1"></a> <a id="source-comparing-az-modules-to-legacy-modules"></a> <a id="source-a-self-aware-method-of-initialization"></a> <a id="source-relationship-with-the-az-framework"></a> <a id="source-smarter-singletons"></a> <a id="source-current-lumberyard-az-modules"></a> <a id="source-lmbrcentral"></a> <a id="source-lmbrcentraleditor"></a>

AZ modules are code libraries built to slot into Lumberyard games and tools. Picture an AZ module as a chunk of C++ compiled into either a static or a dynamic library — a `.lib` or a `.dll` — that puts particular initialization functions in place. The moment a Lumberyard application boots, each module is loaded and those initialization functions fire. By way of them the module wires itself into core technologies: reflection, serialization, [event buses](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md), and the [Working with component entities](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-intro.md).

Pulling your gem's contents up into the global environment is something Lumberyard leans on the AZ module interface to do. Bound to every application is one lone entity, the [system entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-system-entities-configuring.md), and an AZ module is free to hang components on it ahead of activation. Those components hung on the system entity earn the name system components. By and large they're singleton- or manager-style objects that pool resources or hand them off to game components and other systems. As with any entity, a system entity needs its dependencies satisfied; rest assured whatever you depend on has booted and is available once your system component activates.

Modules aren't a new concept for Lumberyard. The Lumberyard game engine is, in point of fact, built out of a pile of older-style modules. Those legacy modules have done well by the engine over the years, yet they bring a handful of weaknesses that AZ modules set out to fix, as the next section lays out.

At present Lumberyard runs both legacy and AZ modules, but its trajectory is toward AZ modules. From Lumberyard 1.5 on, a gem can carry AZ module code, and spinning up a fresh gem is the quickest route to a working new AZ module.

**Note**
The AZCore C++ library, on which AZ modules are constructed, owns the AZ namespace. Those letters *AZ* stand for Amazon; it's a preview-stage name bearing no relation to [Amazon Availability Zones], and it may change.

### Comparing AZ Modules to Legacy Modules

As laid out in the table below, AZ modules carry a clear edge over their legacy counterparts:

****

| --- |--- |--- |
| Topic | Legacy Modules | AZ Modules |
| Compatibility | You can turn a module into an AZ module without sacrificing any functionality.  | Whatever a legacy module pulls off, an AZ module can pull off too. The bulk of AZ module code would happily sit inside a legacy module, but legacy modules likely won't get along with the AZ-module-based Lumberyard tools yet to arrive. |
| Ease of adding services (singleton classes) to modules | Tacking on a service typically drags you into editing CryCommon files: the CryCommon directory needs a file for the singleton's class interface, and gEnv needs a variable that holds the singleton.  | A module assembles components and bolts them onto the system entity. None of the game engine files have to be touched. |
| Ease of use for low-level application features |  Loading late as they do, modules can't furnish low-level features to an application. Each critical feature is forced into one module that loads before the rest.  | Right at the front of the application's startup, modules load and then come up across separate stages. That means any module can put a low-level feature on the table early for the others to lean on afterward. |
| Exposure of properties | There's no consistent way for modules to let users tune a service's settings. Certain services pull settings out of .xml files in the assets directory, and those get edited by hand. | A system component's properties get surfaced to the Lumberyard reflection system by AZ modules. That reflection system then passes the property information along to all the other components. |
| Game engine dependency | Modules are stuck running in the game engine and don't extend gracefully to tools without game code. | Modules carry no tie to the game engine and run fine outside of it. |
| Initialization functions | CryEngine is what the function parameters are bound to. | The AZ framework is what the function parameters are bound to; see the section that follows for more.  |
| Order of initialization | Because singleton code so often relies on what other singletons provide, modules are forced to come up in one very specific sequence — a sequence that isn't obvious. Someone who hasn't seen the module code will struggle to figure their load order out. | Every module declares, out in the open, which system components it depends on. With all system components reviewed, they get ordered against those dependencies and brought up in the right sequence. No module is second-class. |

### A Self-Aware Method of Initialization

Legacy modules come up in a fixed sequence. Since `CrySystem` is loaded and brought online before the game module, it's on the hook to supply every low-level system — logging, file I/O, and the like — that a later module might lean on. The game module can't supply those low-level systems on its own, since it comes online too late.

AZ modules turn that on its head: every one loads as soon as it can, then initializes across stages. Because each module lays out, openly, which system components it relies on, the whole set of system components can be looked over up front, ordered by dependency, and [initialized in the appropriate order](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-system-components.md#az-module-system-components-smart-initialization-order). That opens the door to standing up low-level functionality — a homegrown logging system, say — straight from a game module. For more on how components get ordered for initialization, see [The AZ Bootstrapping Process](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-bootstrap.md).

### Relationship with the AZ Framework

AZ modules are designed to pair with the AZ framework — a bundle of Lumberyard technologies covering reflection, serialization, [event buses](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md), and the [Working with component entities](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-intro.md). While the framework backs game development, it reaches well beyond it. Take Lumberyard tooling such as the Lumberyard Setup Assistant, [Using Asset Processor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-processor.md), and the component entity system: they're built on the AZ framework and AZ modules yet carry no game code at all. As the Resource Compiler assembles slices, it brings AZ modules in so it can extract reflection details about the components they hold.

As code libraries written against the AZ framework, AZ modules come pre-equipped: the moment an AZ framework application loads one, that module already knows how to do work like collecting reflection data about whatever data types are declared within the library.

### Smarter Singletons

The services an AZ module builds — its singleton classes — are constructed on the very same component entity system that Lumberyard leans on for in-game entities. The module just sets a system component on the system entity. Doing so sweeps away a great many of the singleton headaches legacy modules used to saddle you with.

Through the reflection system, Lumberyard Editor's GUI puts entity properties (those of gameplay components) before designers. Lumberyard does the same trick for system components, exposing their properties so you can adjust settings per game. And since a system component is fundamentally just like a gameplay component, you can [use the Project Configurator to edit the properties of system components](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-system-entities-configuring.md) in exactly the manner you'd tweak any in-game component's properties.

### Current Lumberyard AZ Modules

The [gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-gems.md) that ship with Lumberyard are every one built as AZ modules. On top of those, there are two AZ modules that aren't built as Gems.

### LmbrCentral

`LmbrCentral` holds components that wrap up functionality from legacy modules. The `MeshComponent`, for example, leans on `IRenderNode` behind the scenes. `LmbrCentral` is used by game applications.

### LmbrCentralEditor

Components can carry editor-specific implementations that tie into technology the game runtime environment doesn't have. For that reason a separate module, `LmbrCentralEditor`, is used by Lumberyard Editor. It bundles all the code from `LmbrCentral`, plus code meant only for use in tools. The `LmbrCentralEditor` module isn't for use in standalone game applications.
