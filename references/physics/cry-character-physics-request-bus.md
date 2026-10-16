# CryCharacterPhysicsRequestBus: CryCharacterPhysicsRequestBus, Move

<a id="source-crycharacterphysicsrequestbus"></a> <a id="source-move"></a>

Messages handled through this EBus interface are serviced by Cry character physics.

### Move

Asks the Living Entity to move.

**Syntax**

```
void Move(const AZ::Vector3& velocity, int jump)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| velocity | AZ::Vector3 | Requested velocity (direction and magnitude). |
| jump | int | Controls how the value for the velocity parameter is applied within a Living Entity. To change the velocity to the new value, specify 1. To add the value to the current velocity, specify 2. |
