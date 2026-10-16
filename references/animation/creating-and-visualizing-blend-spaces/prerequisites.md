# Creating and Visualizing Blend Spaces

<a id="source-creating-and-visualizing-blend-spaces-controller-nodes-creating-and-simulating-a-physx-ragdoll-creating-blend-trees-"></a> <a id="source-overview"></a> <a id="source-creating-and-visualizing-blend-spaces"></a> <a id="source-creating-and-visualizing-blend-spaces-1"></a> <a id="source-prerequisites"></a>

****

| --- |
| This capability ships as a preview release and may change before it is finalized. |

A blend space is a set of sample motions laid out spatially by their coordinates. Its visual form is a graph carrying xy-axes for those coordinates, and quantities like movement speed, heading, and turn angle are what those xy-axes can represent. Each motion turns up as one point — a white dot — within the graph, or blend space.

Pick a point in the blend space (either interactively or via parameter controls), and your character right away plays a resulting motion worked out from the sample motions and the appropriate blend weights.

Within a 1D blend space the motions match up with points along a line. Within a 2D blend space the motions match up with points across a 2D space.

### Prerequisites

You have to finish the following before blend space nodes can go into the animation graph:
+ Selected an actor
+ Selected a motion set
+ Created an animation graph

For more information, see [Getting Started with the Animation Editor](../getting-started-with-the-animation-editor/creating-a-motion-set.md).
