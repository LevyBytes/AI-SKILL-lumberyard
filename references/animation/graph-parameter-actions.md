# Actions: Actions, Adding Actions to a State, Adding Actions to a Transition

<a id="source-actions"></a> <a id="source-actions-1"></a> <a id="source-adding-actions-to-a-state"></a> <a id="source-adding-actions-to-a-transition"></a>

Actions let you fire off parameter value changes the moment an animation graph state or transition reaches a given state.

You can set the **Parameter Action** on the following:

**State**

**Set actions to trigger upon:**
+ Entering a state – Fires once the state finishes blending into the node and is past its transition
+ Exiting a state – Fires once the state finishes blending out of the node and that node goes inactive

**Transition**

**Set actions to trigger upon:**
+ Entering a transition – Fires the moment a transition gets under way
+ Exiting a state – Fires once a transition has wholly blended into the target state

### Adding Actions to a State

Attach an action to a state when you're after a parameter value change that fires once the state has either finished blending into the node or finished blending out of it.

**To add an action to a state**

1. In the **Animation Editor**, open or create an animation graph.

1. Select a node.

1. On the **Attributes** panel, click **Add action**, then **Parameter Action**.

1. On the **Attributes** panel, under **Parameter Action**, pick a **Trigger Mode**. Your options are one of the following:
   + **On Enter** – Runs a **State** action once the state has finished blending into the node and is past its transition
   + **On Exit** – Runs a **State** action once the state has finished blending out of the node and that node goes inactive
`Illustration: For the Trigger Mode, select On Enter or On Exit. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).(images/actor-animation/char-animation-editor-actions-triggermode.png)`

1. Choose **Select parameter** and pick your preferred parameter.

The name of the parameter you chose takes the place of the text in the **Select parameter** box.
`Illustration: Choose Select parameter and select a parameter. The parameter name replaces the text in the Select parameter box. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).(images/actor-animation/char-animation-editor-actions-selectaction.png)`

1. To switch the action on, set the **Trigger Value** to `1`.

### Adding Actions to a Transition

Attach an action to a transition when you're after a parameter value change that fires either as the transition gets going or once it has wholly blended into the target state.

**To add an action to a transition**

1. In the **Animation Editor**, open or create an animation graph.

1. Select a transition.
`Illustration: Select a transition. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).(images/actor-animation/char-animation-editor-actions-transition.png)`

1. On the **Attributes** panel, click **Add action**, then **Parameter Action**.
`Illustration: To add a Parameter Action, click Add action and then Parameter Action. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).(images/actor-animation/char-animation-editor-actions-addaction-transition.png)`

These options drive the change on a follower graph, but each feeds the follower graph's parameter differently:
   + **Follower Parameter Action** – Supplies a constant value
   + **Symbolic Follower Parameter Action** – Supplies a value the user picks

1. On the **Attributes** panel, under **Parameter Action**, pick a **Trigger Mode**. Your options are one of the following:
   + **On Enter** – Runs the action the moment a transition gets under way
   + **On Exit** – Runs the action once a transition has wholly blended into the target state
`Illustration: For the Trigger Mode, select On Enter or On Exit. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).(images/actor-animation/char-animation-editor-actions-triggermode.png)`

1. Choose **Select parameter** and pick your preferred parameter.

The name of the parameter you chose takes the place of the text in the **Select parameter** box.
`Illustration: Choose Select parameter and select a parameter. The parameter name replaces the text in the Select parameter box. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).(images/actor-animation/char-animation-editor-actions-selectaction.png)`

1. To switch the action on, set the **Trigger Value** to `1`.
**Note**
Set a trigger on a transition and a square appears on the transition line, standing in for the action.

`Illustration: Visual representation of an action set on a transition. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).(images/actor-animation/char-animation-editor-actions-square.png)`
