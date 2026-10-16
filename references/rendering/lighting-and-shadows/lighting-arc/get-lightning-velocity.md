# Lighting Arc: GetLightningVelocity, SetBranchProbability, GetBranchProbablity, SetBranchMaxLevel, GetBranchMaxLevel

<a id="source-getlightningvelocity"></a> <a id="source-setbranchprobability"></a> <a id="source-getbranchprobablity"></a> <a id="source-setbranchmaxlevel"></a> <a id="source-getbranchmaxlevel"></a>

Yields how quickly an arc rises after it fires.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetBranchProbability

Assigns how probable it is that a branch grows off an arc.

A branch (or child arc) is an arc carrying half the size and intensity of its parent. It shares its parent's emission point and target.
+ A value of `0` keeps branches from forming.
+  A value of `0.5` gives a 50% chance of producing a branch.
+  A value of `2.0` gives a 100% chance of producing two branches.

For how to cap the number of branches, see [SetBranchMaxLevel](get-lightning-velocity.md).

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetBranchProbablity

Yields how probable it is that a branch grows off the parent arc.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetBranchMaxLevel

Assigns the most branches that can grow off the parent arc.
+ A value of `0` keeps branches from forming, no matter the branch probability.
+ A value of `3` allows between `0` and `3` branches to form, subject to the branch probability.

**Parameters**
Type: `AZ::u32`

**Return**
None

**Scriptable**
Yes

### GetBranchMaxLevel

Yields the most branches permitted to grow off the parent arc.

**Parameters**
None

**Return**
Type: `AZ::u32`

**Scriptable**
Yes


Prerequisites: [owning Lighting Arc context](lightning-arc-component-properties.md).
