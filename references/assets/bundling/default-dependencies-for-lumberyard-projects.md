# Default dependencies for Lumberyard projects

<a id="source-default-dependencies-for-lumberyard-projects"></a> <a id="source-default-dependencies-for-lumberyard-projects-1"></a> <a id="source-default-dependency-file-locations"></a> <a id="source-default-dependencies-file-format"></a>

Over the course of a Lumberyard project, you'll reuse assets across several levels, or hit assets that ought to be included whether or not they count as a strict dependency. To cover these cases, Lumberyard provides *default dependency files*, which name the assets always required when you bundle your project. Gems lean on default dependencies as well, to make certain their own critical assets always come along.

Default dependencies offer a handy way to list the assets that should be bundled for your project as a whole, and you can apply them when generating any asset list by passing `--addDefaultSeedListFiles`. Hand that argument to an asset bundler command and it gathers up the default dependencies belonging to the Lumberyard engine, the included gems, and your project.

### Default dependency file locations

Default dependency files come at four levels. Each path below is relative to `lumberyard_install\dev`:

****

| Default dependency | File path | Description |
| --- | --- | --- |
| Engine | Engine\Engine_Dependencies.xml | The dependencies packaged into every Lumberyard project. Edit this file only when a single installation produces multiple projects that all need to pull in a specific resource on which even baseline game functionality leans. |
| Gems | Gems\gem_name\Assets\gem_name_Dependencies.xml | The dependencies a named gem requires. As you author a new gem, list here whatever resources it needs regardless of whether a project ever uses them explicitly. Never edit the default dependency file of a gem you aren't writing or customizing yourself. |
| Project | project_name\project_name_Dependencies.xml | Dependencies spanning the whole project. This is the default dependency file you'll edit most often, and it should hold things like game-wide audio, configuration for pre-loading resources at launch, and any other assets that always have to ship with your project. When you create a new project, this dependency file is seeded from the ProjectTemplates\DefaultTemplate${ProjectName}${ProjectName}_Dependencies.xml template. |

**Important**
Don't confuse these with seed lists — they aren't, and commands that modify seed lists won't touch them. The Asset Processor consumes default dependencies to build seed lists in the cache. The Asset Bundler then collects those seed lists once you pass the `--addDefaultSeedListFiles` flag.
A further upshot is that any change to a default dependencies file has to be built by the Asset Processor before the Asset Bundler will see a refreshed seed list.

### Default dependencies file format

These files are written in XML and hold only two element types: `EngineDependencies` and `Dependency`. A default dependency file's root element should always read `<EngineDependencies version="1.0.0">`, with that exact value on the `version` attribute. The only children allowed under the `EngineDependencies` node are `Dependency` elements, and each needs two attributes: `path` and `optional`. `Dependency` elements have no children and no text content at all.

How a given `Dependency` node is handled follows from its attribute values:
+ `optional` – Set to either `true` or `false`, this states whether the bundling process treats the listed asset as strictly required. The common pattern is `true` for asset paths without wildcards and `false` for paths that contain one.
+ `path` – This is the path to the asset(s) to include, and it accepts the `*` wildcard character. A wildcard searches every subdirectory recursively.

Since wildcard matching can sweep up files you'd rather not include as defaults, you can add *exclusion paths*: Dependency entries whose path opens with a `:` character. Whatever falls under an exclusion path is kept out of the default dependencies.

What follows is a sample default dependency list for a project, commented so each node's contribution is clear:

```
<EngineDependencies versionnumber="1.0.0">
    <Dependency path="libs/particles/preloadlibs.txt" optional="true" />        
    <Dependency path="libs/gameaudio/wwise/*.xml" optional="false" />           
    <Dependency path="libs/gameaudio/wwise/levels/*.xml" optional="false" />   
</EngineDependencies>
```
