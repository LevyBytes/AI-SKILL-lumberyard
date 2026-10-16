# Task Manager: Task Manager

<a id="source-task-manager"></a> <a id="source-task-manager-1"></a>

Two task manager instances live in the replica manager: one for updating and one for marshaling replicas. The updating tasks run during the replica manager's `UpdateFromReplica` step, while the marshaling tasks run during the `Marshal` step. A task may run other tasks as it executes. `TaskManager::Add` lines the tasks up in an ordered list, and `TaskManager::Wait` runs a task and blocks until it completes. Whenever an event fires in the replica system, replica manager drops the matching task into `TaskSystem`.

Here are a couple of examples of how this plays out:
+ A user changes a dataset's value inside a replica. That change has to be marshaled out to the other peers, so `OnReplicaChanged` is invoked on `ReplicaManager` and a `ReplicaMarshalTask` gets queued. Since replicas have to go out in creation order, the task's priority follows the replica's creation time. The queued task then runs at the right moment within the `Marshal` step.
+ A new proxy replica gets unmarshaled. When that happens, `OnReplicaUnmarshaled()` is invoked and a `ReplicaUpdateTask` is queued. Its priority is always zero, since the execution order doesn't matter here, and `UpdateFromReplica` is then called to let the user know about the new replica's data.
