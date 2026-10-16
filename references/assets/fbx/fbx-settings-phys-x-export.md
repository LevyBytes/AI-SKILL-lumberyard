# FBX Settings PhysX export: FBX Settings PhysX export, Export PhysX colliders

<a id="source-fbx-settings-physx-export"></a> <a id="source-fbx-settings-physx-export-1"></a> <a id="source-export-physx-colliders"></a>

****

| --- |
| This feature is in preview release and is subject to change.  |

**Actors** and **Meshes** need PhysX colliders so they can handle collision detection, raycast hit detection, overlap testing, and PhysX simulation. Simple parametric primitive shapes in the **PhysX collider** component can stand in as colliders, but plenty of cases call for colliders that hug the render mesh far more closely than basic shapes do.

Inside **FBX Settings**, the **PhysX** tab offers a wide range of options for producing PhysX colliders that strike the right balance of resolution and performance for whatever you're doing.

### Export PhysX colliders

1. Drop your `.fbx` file into a subfolder of your project at `lumberyard_version\dev\your_project`. That `.fbx` file may hold a mesh or an actor.

As an alternative, use **Import** on the **File** menu in Lumberyard Editor to bring the `.fbx` file into your project by copy or move.

1. Track down the `.fbx` in **Asset Browser**.

1. Right-click that `.fbx` in **Asset Browser** and pick **Edit Settings** to bring up **FBX Settings**.

1. Inside **FBX Settings**, on the **PhysX** tab, click the **Hierarchy** button next to **Select meshes** and confirm that only the meshes the **PhysX group** needs are checked in the mesh list.

Those selected meshes can be the visible render meshes, or meshes authored as physics colliders in a content creation application.

Click **Add another physxmesh** to spin up more PhysX mesh groups. Each mesh group produces at least one runtime `.pxmesh` asset. A PhysX mesh group can hold any number of meshes from the **Select meshes** list.

1. Configure the properties on each PhysX mesh group, adding modifiers to them as needed.

Reach for the **Export as** property to produce the right kind of PhysX colliders for your scenario. **Export as** offers three options plus one property worth understanding:
**Triangle mesh**
Triangle mesh builds a triangle mesh collider out of the chosen meshes. Because they can mirror the shape of the visible render mesh faithfully, triangle mesh colliders can deliver high-precision collisions. Their complexity and non-convex nature, though, can cost more performance than convex and primitive colliders. Triangle mesh colliders work only on static and kinematic entities.
**Primitive**
Primitive either takes the chosen primitive shape or works out the best-fitting primitive shape for the collider from the selected meshes, then fits that shape automatically over them. The available primitive shapes are box, sphere, and capsule. Primitives give the best simulation performance, but may not hug the visible render mesh's shape closely. They work on static, kinematic, and dynamic entities.
**Convex**
Convex produces a convex hull wrapped around the chosen meshes. A convex collider tracks the visible render mesh's shape more faithfully than a primitive does, for a small performance hit. Convex colliders work on static, kinematic, and dynamic entities.
**Decompose Meshes**
While building **Primitive** or **Convex** colliders, you can choose to decompose meshes. Switched on, **Decompose Meshes** splits the selected meshes into roughly convex pieces, then fits a primitive or convex hull to each piece. The outcome is many small colliders that follow the visible render mesh's shape more closely. It's handy for auto-generating colliders on characters and other complex meshes without hand-authoring colliders in a content application or fitting primitive colliders by hand.

For more on **PhysX mesh group** properties and modifiers, see [FBX Settings PhysX tab](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/fbx-settings-physx-tab.md).

1. Click the **Update** button in the bottom-right of the **FBX Settings** window. A **File progress** window appears showing any issues hit during asset processing. Click **OK** to dismiss the **File progress** window. This either creates or updates the `.assetinfo` file. **Asset Processor** then processes the `.fbx` on its own and produces the runtime `.cgf` files for meshes, `.pxmesh` files for PhysX, and `.mtl` files for materials.

1. Close the **FBX Settings** window.
**Note**
After you make changes and close **FBX Settings**, a pop-up may warn about unsaved changes. That's a known issue you can ignore.
