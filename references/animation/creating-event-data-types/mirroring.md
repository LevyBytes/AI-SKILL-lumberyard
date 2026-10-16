# Creating EventData Types: Mirroring

<a id="source-mirroring"></a>

`EMotionFX` lets you mirror motions through code. As a motion is mirrored, its sync events have to be mirrored alongside it. To flag that mirroring, the `HashForSyncing` method takes an `isMirror` parameter.

Picture, for instance, using an `EventDataSyncable` subclass to mirror a horse's gait. An integer field stands in for the horse's feet following the convention below.

```
0=left rear 
1=right rear 
2=left front 
3=right front
```

Write your `HashForSyncing` as shown below.

```
size_t HashForSyncing(bool isMirror) const
{
    if (!isMirror)
    {
        return m_footIndex;
    }
    // Translate left foot (an even foot index) to right foot, and vice
    // versa
    return (m_footIndex % 2 == 0) ? m_footIndex + 1 : m_footIndex - 1;
}
```

By default, `HashForSyncing` hands back the hash of the type's type ID and pays no attention to the `isMirror` parameter.


Prerequisites: [owning Creating EventData Types context](overview.md).
