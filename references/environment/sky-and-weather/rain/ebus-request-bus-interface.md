# Rain: EBus Request Bus Interface, Request Bus Example Script

<a id="source-ebus-request-bus-interface-2"></a> <a id="source-request-bus-example-script"></a>

Talk to other components in your game with these request functions on the EBus interface. Use this EBus to reach an entity that carries a **Rain** component. It's available both at game run time and while editing, and you can get at it from C++, Lua, and the **Script Canvas** editor.

When set, the individual setters on this bus refresh the rain simulation right away. Changing several parameters this way can hurt performance. To dodge that, set many parameters in one shot with GetRainOptions and SetRainOptions.

For more information , see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

****

| Request Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| Enable | Turns rain effects on. | None | None | Yes |
| Disable | Turns rain effects off. | None | None | Yes |
| Toggle | Flips rain effects on or off. | None | None | Yes |
| IsEnabled | Gives back `true` when rain effects are on. | None | Type: Boolean | Yes |
| SetIgnoreVisAreas | Sets whether rain effects skip visible areas. At `true`, rain shows even inside visible areas. At `false`, no rain renders in a visible area.  For more information, see the **[VisArea](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-vis-area.md)** component. | Type: Boolean | None | Yes |
| GetIgnoreVisAreas | Gives back `true` when rain effects skip visible areas. | None | Type: Boolean | Yes |
| SetDisableOcclusion | Sets whether rain effects reach objects flagged as occluders. Turning on the **Rain occluder** parameter in an object's **Mesh** component keeps rain from touching it. For more information, see [Mesh Component: Advanced Options](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-static-mesh.md#static-mesh-properties-advanced). At `true`, objects flagged as rain occluders get rain effects. At `false`, those objects skip rain effects. | Type: Boolean | None | Yes |
| GetDisableOcclusion | Gives back `true` when rain effects reach objects flagged as occluders. | None | Type: Boolean | Yes |
| SetRadius | Sets how wide rain effects span. The **Rain** component makes puddles only within the set radius, while raindrops always render across the level. | Type: Float | None | Yes |
| GetRadius | Gives back how wide rain effects span. | None | Type: Float | Yes |
| SetAmount | Sets the total amount of rain, puddles, and splashes. | Type: Float | None | Yes |
| GetAmount | Gives back the total amount of rain, puddles, and splashes. | None | Type: Float | Yes |
| SetDiffuseDarkening | Sets how much darkening lands on the surfaces rain touches. | Type: Float | None | Yes |
| GetDiffuseDarkening | Gives back how much darkening lands on the surfaces rain touches. | None | Type: Float | Yes |
| SetRainDropsAmount | Sets how many raindrops appear. | Type: Float | None | Yes |
| GetRainDropsAmount | Gives back how many raindrops appear. | None | Type: Float | Yes |
| SetRainDropsSpeed | Sets how fast raindrops fall. | Type: Float | None | Yes |
| GetRainDropsSpeed | Gives back how fast raindrops fall. | None | Type: Float | Yes |
| SetRainDropsLighting | Sets how bright the raindrops are. | Type: Float | None | Yes |
| GetRainDropsLighting | Gives back how bright the raindrops are. | None | Type: Float | Yes |
| SetPuddlesAmount | Sets the depth and brightness of the puddles. | Type: Float | None | Yes |
| GetPuddlesAmount | Gives back the depth and brightness of the puddles. | None | Type: Float | Yes |
| SetPuddlesMaskAmount | Sets how strong the puddle mask on the puddles is. | Type: Float | None | Yes |
| GetPuddlesMaskAmount | Gives back how strong the puddle mask on the puddles is. | None | Type: Float | Yes |
| SetPuddlesRippleAmount | Sets the strength and frequency of ripples in puddles. | Type: Float | None | Yes |
| GetPuddlesRippleAmount | Gives back the strength and frequency of ripples in puddles. | None | Type: Float | Yes |
| SetSplashesAmount | Sets how strong the splash effects the rain makes are. | Type: Float | None | Yes |
| GetSplashesAmount | Gives back how strong the splash effects the rain makes are. | None | SnowOptions | Yes |
| SetRainOptions | Sets every option on the **Rain** component. | RainOptions | None | Yes |
| GetRainOptions | Gives back a data structure holding every option on the **Rain** component. | None | RainOptions | Yes |
| UpdateRain | Points Lumberyard at this **Rain** component as the basis for rain effects. Whichever **Rain** component is invoked last wins, and Lumberyard uses it. | None | None | Yes |

### Request Bus Example Script

```
function example:OnActivate()
    RainComponentRequestBus.Event.SetAmount(self.entityId, 5.0)
    RainComponentRequestBus.Event.Toggle(self.entityId)
end
```

Prerequisites: [owning Rain context](turning-rain-on-or-off.md).
