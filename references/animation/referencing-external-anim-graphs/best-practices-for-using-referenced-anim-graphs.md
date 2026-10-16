# Referencing External Anim Graphs: Best Practices for Using Referenced Anim Graphs, Tips for Working with Referenced Anim Graphs

<a id="source-best-practices-for-using-referenced-anim-graphs"></a> <a id="source-tips-for-working-with-referenced-anim-graphs"></a>

Keep these recommended practices in mind when referencing anim graphs:
+ **Keep track of your referencing hierarchy** – Maintaining a chart of your anim graphs and how they reference one another is one good way to stay on top of the hierarchy. Such a chart lets developers and testers see at a glance which anim graphs a given change touches. It also reveals whether the anim graph in front of you is itself referenced by another.
+ **Directory hierarchy** – Mirror your referencing hierarchy in how you lay out anim graph directories and files. As an example, anim graphs sitting higher in the hierarchy reference assets deeper down, never the other way around.
+ **Minimize parameter count** – Hold the parameter count in referenced anim graphs as low as you can, since a large number of parameters drives up complexity.
+ **Manage motion sets effectively** – For handling motion sets while referencing anim graphs, weigh these approaches:
  + Keep motion sets separate, with each one holding the motions for a single anim graph.
  + Build a single large motion set for a leader anim graph. That set would carry the leader's motions plus every motion any of the referenced anim graphs draws on.
**Note**
Either approach still lets the referenced anim graph be tested on its own.

### Tips for Working with Referenced Anim Graphs

Steer clear of these habits while working with referenced anim graphs:
+ **Changing an anim graph that is referenced by another** – Editing an anim graph that some other anim graph references risks breaking its behavior. Strip a parameter that the other anim graph relies on, for example, and that parameter falls back to its default value. The result can be behavior you didn't expect.
+ **Renaming, moving, or deleting an anim graph** – Renaming, relocating, or removing an anim graph alters its asset ID. As a result, every anim graph pointing at the renamed, moved, or deleted one needs updating too. With a system tracking your referencing hierarchy in place (as noted in [Best Practices](../../rendering/shaders/templ-beam-proc-shader.md)), spotting which anim graphs are affected and which need fixing becomes straightforward.


Prerequisites: [owning Referencing External Anim Graphs context](benefits.md).
