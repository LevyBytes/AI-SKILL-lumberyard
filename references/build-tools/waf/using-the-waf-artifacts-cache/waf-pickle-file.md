# Using the Waf Artifacts Cache: Waf Pickle File, Loading Data from a Waf Pickle File, Overriding the Task's `uid` and `env` Signatures, Executing Tasks

<a id="source-waf-pickle-file"></a> <a id="source-loading-data-from-a-waf-pickle-file"></a> <a id="source-overriding-the-tasks-uid-and-env-signatures"></a> <a id="source-executing-tasks"></a>

Information about Waf targets is kept in the Waf pickle file.

On a clean build, the Waf cache feature relies on a signature computed before `run()` is called to judge the task's runnable status. Yet shifts in node dependencies, outputs, or build environment can move that signature in the span separating the `run()` call from the `post_run()` call. Folding the cached Waf pickle file into the local Waf pickle file helps Waf pull the right dependencies for a task and land on a signature that matches the task signature from the cache.

These are the attributes the Waf pickle file carries.

****

| Attribute | Description | Type |
| --- | --- | --- |
| root | The node that represents the root of the file system. | Node. |
| node_deps | Implicit dependencies. | Dictionary mapping of a task-computed uid to nodes. |
| raw_deps | Implicit file dependencies that could not be resolved. | Dictionary mapping of a task-computed uid to any serializable type. |
| task_sigs | Signature of the tasks that are run. | Dictionary mapping of a task-computed uid to a hash that represents the task's signature. |
| azcg | Data for AzCodeGen tasks. | Dictionary mapping of a task-computed uid to a list of AzCodeGen saved data. |
| cached_engine_path | Engine path for the build that created the cached pickle file. | String |
| cached_tp_root_path | Third-party path for the build that created the cached pickle file. | String |

#### Loading Data from a Waf Pickle File

For the Waf artifacts cache to work, Waf has to hold the latest build pickle data from a cached pickle file and then merge it with the local build pickle data. When an entry keyed by the task `uid` shows up in both the local and cached data, the local one wins. If the merged data carries node instances from the cached build that can't be used in the current build, those node instances get rebuilt for the current build.

The workflow is laid out in the diagram below.

Illustration: Waf pickle file data loading sequence ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-artifacts-cache.md)).

### Overriding the Task's `uid` and `env` Signatures

When the Waf artifacts cache runs across multiple machines with differing paths, the task's `uid` and `env` signature must not hinge on an absolute path. So with the Waf artifacts cache on, the way the task's `uid` and `env` signatures are computed is overridden and the absolute path is turned into a relative one.

### Executing Tasks

With the Waf artifacts cache on, it attempts to pull the target files from the cache ahead of running a task. On a cache miss or a hiccup during file transfer, the task gets run and its freshly built target files are then pushed up to the Waf artifacts cache after `post_run()` fires.

When the target files copy out of the Waf artifacts cache successfully, Waf bypasses the `run` function and calls `post_run()`. Because Lumberyard tailors the `run` and `post_run` functions per task type, it's able to update a task's dependencies, outputs, or build environment—which shifts the task's signature. Whenever that `run` function gets bypassed, the `post_run` function is where Lumberyard refreshes the task's dependencies, outputs, or build environment, keeping the signature consistent.

Take the `AzCodeGen` task as an example: while its `run` function executes, it revises the task's `INCPATHS` and spins up new linking tasks. Should that task's target output files come back from the cache successfully, its run function is bypassed, and Lumberyard instead leans on the `post_run` function to revise the task's `INCPATHS` and create those new linking tasks.

The workflow is laid out in the diagram below.

Illustration: Waf artifacts cache task execution workflow ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-artifacts-cache.md)).


Prerequisites: [owning command, object or section context](improvements-in-build-time.md).
