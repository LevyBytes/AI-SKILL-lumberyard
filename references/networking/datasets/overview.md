# Datasets: Datasets, Task Manager, Remote Procedure Calls Rpcs, Replica Manager ..., Overview, Datasets

<a id="source-datasets-task-manager-remote-procedure-calls-rpcs-replica-manager-"></a> <a id="source-overview"></a> <a id="source-datasets"></a> <a id="source-datasets-1"></a>

`DataSet` objects let you keep session state in sync over the network. The moment a value in the dataset changes, the updates go out automatically. A dataset can hold any type, provided that type supports the assignment and comparison operators. Your `DataSet` declaration may name a custom marshaler; leave one out and the `DataSet` object falls back on `GridMate::Marshaler<T>`.

A `DataSet` has to be declared within a `ReplicaChunk` object, and a single `ReplicaChunk` object can carry as many as 32 `DataSet` objects. You're required to give the dataset constructor a debug name.

The example below declares a `ReplicaChunk` object holding two `float` `DataSet` objects. One leans on the default marshaler; the other uses a custom marshaler named `MyCustomMarshaler`.

```
class MyChunkType : public GridMate::ReplicaChunk
{
    public:
    MyChunkType()
        : m_synchedFloat("SynchedFloat")
        , m_synchedHalf("SynchedHalf")
    {
    }
 
    GridMate::DataSet<float> m_synchedFloat;
    GridMate::DataSet<float, MyCustomMarshaler> m_synchedHalf;
};
```

You can optionally tie a dataset to a callback on the chunk interface, so that the callback runs whenever fresh data shows up.

```
class MyChunkType : public GridMate::ReplicaChunk
{
public:
    MyChunkType()
        : m_synchedFloat("SynchedFloat")
    {
    }
 
    // Callback to call when new data arrives.
    void OnSynchedFloatData(const float& newValue, const GridMate::TimeContext& timeContext);
 
    GridMate::DataSet<float>::BindInterface<MyChunkType, &MyChunkType::OnSynchedFloatData> m_synchedFloat;
};
```

Datasets come with a guarantee of [Eventual consistency]. Ordinarily a dataset propagates unreliably. So that it can ride out possible packet losses while keeping latency down, GridMate sequences events like this:

1. A user alters a value in the dataset.

1. That fresh value gets broadcast out to the remote peers.

1. Changes to the dataset cease.

1. A grace period, whose length the user can configure, passes.

1. One final update is sent reliably.

1. Propagation pauses, to save bandwidth, until the next change comes.

You can adjust how long the grace period in step 4 lasts by calling `SetMaxIdleTime`:

```
...
GridMate::DataSet<Vector3> m_pos;
...
 
...
m_pos.SetMaxIdleTime(5.f);  // Suspend sending if m_pos has not changed for 5 ticks
...
```
