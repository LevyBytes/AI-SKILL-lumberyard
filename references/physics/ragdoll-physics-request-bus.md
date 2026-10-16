# RagdollPhysicsRequestBus: RagdollPhysicsRequestBus, EnterRagdoll, ExitRagdoll

<a id="source-ragdollphysicsrequestbus"></a> <a id="source-enterragdoll"></a> <a id="source-exitragdoll"></a>

Carries the messages handled by the Cry character physics ragdoll behavior.

### EnterRagdoll

Switches an entity that has a skinned mesh component away from its present physics and over to ragdoll physics.

**Syntax**

```
void EnterRagdoll()
```

### ExitRagdoll

Turns the ragdoll component off and brings the entity's physics component back online.

**Syntax**

```
void ExitRagdoll()
```
