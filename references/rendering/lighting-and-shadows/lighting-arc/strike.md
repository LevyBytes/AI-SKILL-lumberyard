# Lighting Arc: Strike, Beam, Timing

<a id="source-strike"></a> <a id="source-beam"></a> <a id="source-timing"></a>

These are the strike options on the **Lightning Arc** component:

**Time Min**
The shortest time an arc stays alive.

**Time Max**
The longest time an arc stays alive.

**Fade Out**
How long an arc takes to fade away.

**Segment Count**
How many segments make up an arc. Add more segments to give the arcs a more winding look.

**Point Count**
How many points each segment has. Add more points to amplify the noise effect set by the **Fuzziness** parameter.

**Max Strike Count**
How many arcs this **Lightning Arc** component can keep alive simultaneously.

#### Beam

These are the beam options on the **Lightning Arc** component:

**Size**
How wide the arcs from the **Lightning Arc** component are. Branches that split off the beam come out at half this width.

**Tex Tiling**
Texture tiling derived from the arc beam's world size. See [SetBeamTexTiling](set-max-strike-count.md) for details.

**Tex Shift**
How quickly the arc's animation cycles through textures. See [SetBeamTexShift](set-beam-tex-shift.md) for details.

**Tex Frames**
How many frames make up the arc's animation.

**Tex FPS**
How many frames per second the arc's animation runs at.

### Timing

These are the timing options on the **Lightning Arc** component:

**Delay**
The time, in seconds, between fired arcs.

**Delay Variation**
How much the time between fired arcs varies. See [SetDelayVariation](set-delay-variation.md) for details.


Prerequisites: [owning Lighting Arc context](lightning-arc-component-properties.md).
