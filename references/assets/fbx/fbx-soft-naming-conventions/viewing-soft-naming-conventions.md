# FBX soft naming conventions

<a id="source-fbx-soft-naming-conventions-using-the-lightingarc-sample-chatplay-gem-emotion-fx-animation-gem-"></a> <a id="source-overview"></a> <a id="source-fbx-soft-naming-conventions"></a> <a id="source-fbx-soft-naming-conventions-1"></a> <a id="source-viewing-soft-naming-conventions"></a> <a id="source-soft-naming-convention-parameters"></a>

When authoring assets in content tools like Autodesk 3ds Max or Maya, you can lean on soft naming conventions. These are prefixes or suffixes attached either to scene nodes or to the `.fbx` file name itself. Inside Lumberyard, **Asset Processor** spots each soft naming convention and carries out a matching action.

Lumberyard offers soft naming conventions to spare content creators the steps they'd otherwise perform by hand in **FBX Settings**. Based on whichever conventions you apply, **Asset Processor** wires the corresponding modifiers into the scene settings on its own.

**Contents**
+ [Viewing soft naming conventions](viewing-soft-naming-conventions.md)
+ [Soft naming convention parameters](viewing-soft-naming-conventions.md)
+ [Examples](examples.md)
+ [Configuring soft naming conventions](examples.md)
+ [Moving FBX files between projects](moving-fbx-files-between-projects.md)

**Note**
**FBX Settings** depends on the Scene Processing gem, which is turned on by default.

The conventions in use today, and the actions tied to each, appear in the table below.

**Default soft naming conventions**

| Soft Naming Convention | Method | Supported Modules | Example | Asset Processor Action |
| --- | --- | --- | --- | --- |
| _phys | Apply suffix to node name. | CryPhysics, PhysX | legMesh_phys | Nodes with the _phys suffix are treated as a physics proxy. A physics proxy modifier is automatically added. |
| `_lod1` `_lod2` `_lod3` `_lod4` `_lod5` | Apply suffix to node name. | Graphics | `jack_lod1` `jack_lod2` `jack_lod3` `jack_lod4` `jack_lod5` | Nodes are treated as LoD meshes. The scene settings automatically add an LoD modifier with each suffixed node. |
| _ignore | Apply suffix to node name. | Graphics and CryPhysics | jackSkeleton_ignore | Asset Processor ignores and doesn't process nodes with the _ignore suffix. |
| _anim | Apply suffix to file name. | CryAnimation | jackMoves_anim.fbx | For .fbx file names with the _anim suffix, Asset Processor processes only the animations in the .fbx file. |

### Viewing soft naming conventions

The System Entity Editor lets you inspect the soft naming conventions your project currently uses.

**To view the soft naming conventions**

1. Within **Project Configurator**, open **Advanced Editor Settings** for your project.

1. Open up the **Scene Processing Config** section, where the soft naming conventions live.
**Note**
Should the **Scene Processing Config** section be missing, click **Add Component**, then pick **Scene Processing Config**.
![Example System Entity Editor for default soft naming conventions.]

### Soft naming convention parameters

Through the System Entity Editor you can match files against whatever pattern you set for a node name or file name. Each soft naming convention is matched by the node-name or file-name pattern you provide.

Matching can be done three ways:

**Postfix**
Tests whether the node or file name ends with the given pattern. For file names, the extension is left out.

**Prefix**
Tests whether the node or file name begins with the given pattern. Any paths preceding the node or file name are ignored here.

**Regex**
When you need elaborate pattern matching, regular expressions can target a full node (say, `root.group_a.group_b.mesh`) or file path (say, `example/file/object.fbx`). It's the more involved route but pays off when you want fine-grained control — for instance, you could make every file under an `/animation/` directory export animation files only.

Under **Node name settings**, the choices available are:

**Virtual type**
Lists the virtual types a node becomes once its pattern matches. A single node can take on several virtual types.

**Include child node**
When on, the virtual type extends to the node plus all of its children. This lets you apply the change to a parent and every descendant without writing a separate rule per child.

Under **File name settings**, the choices available are:

**Virtual type**
Lists the virtual types a file becomes once its pattern matches.

**Graph type**
Pick one or more graph types the virtual type should target.

**Inclusive**
When on, the virtual type covers every selected graph node type. When off, it covers every graph node type left unselected.
