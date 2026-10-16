# Animation Editor Concepts and Terms

<a id="source-adding-parameters-to-an-animation-graph"></a> <a id="source-adding-a-parameter-node-to-a-blend-tree"></a> <a id="source-about-motion-sets"></a> <a id="source-about-state-machines"></a>

The **Parameters** pane is where you add parameters to an animation graph.

**To add a parameter to an animation graph**

1. In Lumberyard Editor, choose **Tools**, **Animation Editor**.

1. In the **Parameters** pane, click the green **+** icon.

1. In the **Create Parameter** dialog box, specify the parameter name, description, and the value type.

To feed input into animation graph nodes, you can pick from these value types:
   + **Float (slider)**
   + **Float (spin box)**
   + **Boolean (checkbox)**
   + **Tag (checkbox)**
   + **Integer (slider)**
   + **Integer (spin box)**
   + **Vector2**
   + **Vector3**
   + **Vector3 gizmo**
   + **Vector4**
   + **String**
   + **Color**
   + **Rotation**
   + **Group**

Naming your parameter types helps flag what each control is for. You might label parameters as `movement_speed`, `movement_direction`, `jumping` and `attacking`, for instance. Wearing the hats of artist and game designer, you choose whichever parameters best steer your animation graph.

`Illustration: Create parameters for an animation graph in the Animation Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-concepts-and-terms.md)).(animation-editor-parameters-pane.png)`

### Adding a Parameter Node to a Blend Tree

Once your parameters exist in the **Parameter** pane, you're free to drop a parameter node into your blend tree.

**To add a parameter node to your blend tree**

1. In the **Animation Editor**, right-click the animation graph grid and choose **Create Node**, **Sources**, **Parameters**.

1. In the **Attributes** pane, click **select parameter** and specify the parameter that you want.

`Illustration: Select your parameter in your animation graph in the Animation Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-concepts-and-terms.md)).(animation-editor-attributes-pane-02.png)`

You can give parameter nodes new names and wire them to feed input into other nodes. In the example below, the **speed_parameter** node supplies input to the blend tree.

`Illustration: Use parameter nodes in the Animation Editor to specify parameter types and values for your animation graph. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-concepts-and-terms.md)).(animation-editor-blend-tree.png)`

### About Motion Sets

A motion set gathers a group of motions, each one pointing to a particular motion file and labeled by a string ID such as *idle_motion1*. When building motion nodes, what you supply is the motion's string ID rather than the motion file itself. The same animation graph can pair with different motion sets. You could, for example, author one animation graph defining the animation behavior of a controllable human character and reuse that same graph on a frog. Since a frog moves unlike a human, you would assign the frog its own motion sets. Sharing animation graphs across characters means you avoid authoring a separate graph for each character type.

Pairing an animation graph and a chosen motion set onto a particular actor instance yields what's called an *animation graph instance*. Each such instance carries its own distinct set of parameter values. An army of 100 soldiers, for instance, runs on 100 separate animation graph instances, letting you animate every soldier on its own.

Motion sets can be hierarchical as well. A child motion set can override certain motions inherited from its parent. Apply a child motion set to a character and it draws every motion shared by the parent except those the child set specifies. You might, for example, build a character that reuses 90% of the parent's motions yet carries custom motions all its own.

### About State Machines

A state machine holds a collection of states joined together by transitions. Each transition runs from one node to another and carries properties such as how long the transition takes. As the animation shifts from one state to the next, the transition blends the outputs of both states together.

Transition conditions are the conditions tied to a given transition. They might, for example, weigh one parameter value against another to check whether that parameter exceeds the specified value. Meeting the condition fires the trigger for the transition. If the speed parameter rises above 0, for instance, a character moves from an idle to a run state. A single transition can carry several conditions, and the transition fires only once every condition is satisfied.


Prerequisites: [owning Animation Editor Concepts and Terms context](about-animation-graphs.md).
