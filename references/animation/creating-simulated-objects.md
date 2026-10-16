# Creating Simulated Objects: Creating Simulated Objects, Prerequisites

<a id="source-creating-simulated-objects"></a> <a id="source-creating-simulated-objects-1"></a> <a id="source-prerequisites-1"></a>

While you animate a character (actor), your actor may wear items that move out of step with the main motion. As an example, if your actor runs while wearing a backpack, the backpack may sway back and forth. To reproduce that dynamic movement, you build a simulated object. A simulated object works as a container for the bones on your actor. Inside the **Animation Editor**, you get to dictate how slack items — chains, backpacks, long hair, and so on — react to the actor's motion.

**Note**
Simulated objects don't register collisions against ragdoll colliders or against PhysX entities placed in the level.

Over this procedure, you'll do the following:

1. Build a simulated object and attach it to an actor.

1. Drop colliders onto the skeleton so the object collides with the actor's body.

1. Tune your settings so the animation comes out smoother and more realistic.

1. Watch the simulation in the render window.

### Prerequisites

Before starting, you have to do the following:
+ Using Project Configurator, turn on the [Samples Project](../samples/samples-project.md).
+ Within the **Animation Editor**, finish the following:
  + Import your actor, such as the `rinActor.fbx` file
  + Create a motion set
  + Import your motions, such as the `rin_Run.fbx`

For more information, see [Step 1: Creating a Motion Set](getting-started-with-the-animation-editor/creating-a-motion-set.md).

**Topics**
+ Prerequisites
+ Setting Up a Simulated Object
+ Setting Up the Simulated Object Anim Graph Node
+ Setting Up Simulated Object Colliders
+ Using Debug Mode to Refine the Simulation
+ Using Parameters to Adjust the Animation During Runtime
