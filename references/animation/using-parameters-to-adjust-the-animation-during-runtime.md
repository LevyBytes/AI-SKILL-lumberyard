# Using Parameters to Adjust the Animation During Runtime: Using Parameters to Adjust the Animation During Runtime

<a id="source-using-parameters-to-adjust-the-animation-during-runtime"></a> <a id="source-using-parameters-to-adjust-the-animation-during-runtime-1"></a>

You can tune the **SimulatedObject** node's animation at runtime. The way to do it is to build a **Parameter** node and wire it to the node in the anim graph. Skip that and the **SimulatedObject** node falls back on whatever properties you set in the **Attributes** panel.

**To adjust the animation during runtime**

1. In the **Parameters** panel, click the **+** icon and choose **Add parameter**.

1. Fill in the values below.

1. For **Value type**, pick **Float (slider)**.

1. For **Name**, type **Stiffness**.

1. For **Default**, type **1.0**.

1. For **Minimum** to **1.0**.

1. For **Maximum**, type **100**.
**Example**

Your parameter ought to resemble the following.

1. Click **Create**.

1. Run through **Steps 2** and **3** again, but set **Name** to **Gravity**, **Default** to **1.0**, **Minimum** to **0**, and **Maximum** to **5**.

1. Run through **Steps 2** and **3** again, but set **Name** to **Damping**, **Default** to **1.0**, **Minimum** to **1**, and **Maximum** to **100**.

1. Run through **Steps 2** and **3** again, but set **Name** to **Weight**, **Default** to **1**, **Minimum** to **0**, and **Maximum** to **1**.
**Example**

Your parameters ought to resemble the following.

1. In the **Anim Graph** grid, right-click and choose **Create Node**, **Sources**, **Parameters**.

1. On the **Parameters0** node, wire the **Stiffness** output to the **Stiffness factor**, the **Gravity** output to the **Gravity factor**, and so on for the rest.
**Example**

Your graph ought to resemble the following.

1. Play the anim graph and drag the **Parameters** sliders to watch your changes take effect.

**Note**
The simulated object, simulated joints, and anim graph parameters share these properties: **Stiffness**, **Gravity**, **Damping**
As you adjust them, the **Animation Editor** computes the results from the following:
Stiffness factor parameter `X` simulated object stiffness `X` simulated joint stiffness
Gravity factor parameter `X` simulated object gravity `X` simulated joint gravity
Damping factor parameter `X` simulated object damping `X` simulated joint damping
