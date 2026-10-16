# Render Nodes: Render Nodes, Truetype Fonts, Additional Workflow, Best Practices Working With The Infinite Ocean Component ..., Overview, Render Nodes

<a id="source-render-nodes-truetype-fonts-additional-workflow-best-practices-working-with-the-infinite-ocean-component-"></a> <a id="source-overview"></a> <a id="source-render-nodes"></a> <a id="source-render-nodes-1"></a>

For drawing objects into a world, Lumberyard introduces two ideas: the render node and the render element. A render node stands for a general object inside the 3D engine. Among their roles, render nodes help assemble the hierarchy used for visibility culling, optionally take part in physics interactions, and drive rendering.

To actually render, a render node registers itself with the renderer and supplies a matching render element that carries out the object's drawing. Render objects assist with this, as the sample code below demonstrates.
