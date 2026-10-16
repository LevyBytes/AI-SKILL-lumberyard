# Creating Child Emitters: Creating Child Emitters

<a id="source-creating-child-emitters"></a> <a id="source-creating-child-emitters-1"></a>

Building a child emitter means first setting the parent effect, then attaching the child emitter onto the parent particles. You can hang several child emitters off a single parent particle. A particle effect may carry any number of child effects (also called subeffects), and you nest them within a library by dragging and dropping them where you want.

**To create child emitters**

1. From Lumberyard Editor, open **Tools**, **Particle Editor**.

1. Within the **Libraries** panel, right-click the emitter you want to give a child emitter. Pick **Add New**, **Add Particle**.

1. Give the child emitter a name, then press **Enter**.

**To assign an existing emitter to be a child**
+ Release one emitter on top of another, and it tucks beneath as a child.

**To remove a child emitter from a parent**
+ Move the child emitter to wherever you prefer. Dropping it on the library name instead detaches it from its parent, and it then lands at the foot of the emitter stack.

Lumberyard offers two kinds of child effects:
+ **Regular child effects** – These act as standalone effects, even though they spawn with and attach to their parent. Each carries its own parameters and lifetime, so the overall effect can be built from several parts.
+ **Second-generation child effects** – These attach to the parent effect's individual particles. One separate emitter spawns per parent particle, and those emitters ride along with their parent particles. That opens the door to more elaborate effects. You can nest second-generation effects repeatedly to reach third-generation (and beyond) effects.

One example of a child effect is hanging an emitter on a parent particle so it leaves trailing particles behind. You pull this off with the **Spawn Indirection** attribute.
