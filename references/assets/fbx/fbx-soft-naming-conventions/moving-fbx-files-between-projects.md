# FBX soft naming conventions: Moving FBX files between projects

<a id="source-moving-fbx-files-between-projects"></a>

Soft naming conventions are tied to a single project, which means two projects can treat the same `.fbx` file in different ways.

**To process the FBX file the same way between projects**

1. Inside the **FBX Settings** tool, open the `.fbx` file you intend to relocate.

1. Click **Update** at least once, which produces a manifest (`.fbx.assetinfo`) file.

1. When you carry the `.fbx` file over to another project, bring the manifest file along too. Doing so keeps the `.fbx` processing identical no matter which soft naming conventions are in place.


Prerequisites: [owning FBX soft naming conventions context](viewing-soft-naming-conventions.md).
