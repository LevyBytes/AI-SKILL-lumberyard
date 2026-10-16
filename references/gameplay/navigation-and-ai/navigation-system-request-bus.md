# NavigationSystemRequestBus: NavigationSystemRequestBus, RayCast

<a id="source-navigationsystemrequestbus"></a> <a id="source-raycast"></a>

Requests handled by the navigation system component. At the moment it holds just the one function, `RayCast`.

### RayCast

Builds a pathfinding request to head toward the named entity.

**Syntax**

```
virtual NavRayCastResult RayCast(const AZ::Vector3& begin, const AZ::Vector3& direction, float maxDistance) { return NavRayCastResult(); }
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| begin | Vector3 | The origin of the ray. |
| direction | Vector3 | The direction for the ray to travel. |
| maxDistance | float | The maximum distance the ray travels. |

**Returns:** A `NavRayCastResult`.

`NavRayCastResult` has the following structure.

****

| Parameter | Type | Description |
| --- | --- | --- |
| bool m_collision | Boolean | Returns true if there was a collision. The default is false. |
| m_position | Vector3 | The position of the hit in world space. The default is AZ::Vector3::CreateZero(). |
| m_meshId | NavigationMeshId | The mesh ID of the navigation mesh hit. This is callable from Lua script. The default is 0. |
